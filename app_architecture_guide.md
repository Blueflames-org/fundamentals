# Complete App Architecture Guide
## PostgreSQL + Node.js + Express + React

---

## TABLE OF CONTENTS
1. Database Design (PostgreSQL)
2. Backend Architecture (Node.js/Express)
3. Frontend Architecture (React)
4. Authentication Flow
5. Data Loading & Storage
6. Error Handling

---

## 1. DATABASE DESIGN (PostgreSQL)

### 1.1 Users Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  username VARCHAR(100) UNIQUE NOT NULL,
  
  -- Profile data
  profile_picture_url TEXT,
  bio TEXT,
  is_premium BOOLEAN DEFAULT FALSE,
  subscription_tier VARCHAR(50) DEFAULT 'free', -- 'free', 'pro', 'business'
  
  -- Account status
  email_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_login TIMESTAMP,
  
  -- Account preferences
  theme VARCHAR(20) DEFAULT 'light', -- 'light' or 'dark'
  notifications_enabled BOOLEAN DEFAULT TRUE,
  
  -- Soft delete
  deleted_at TIMESTAMP
);

-- Indexes for fast lookups
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_deleted ON users(deleted_at);
```

### 1.2 User Settings Table

```sql
CREATE TABLE user_settings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID UNIQUE NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  
  -- Privacy settings
  profile_public BOOLEAN DEFAULT TRUE,
  show_online_status BOOLEAN DEFAULT TRUE,
  allow_messages_from VARCHAR(50) DEFAULT 'anyone', -- 'anyone', 'friends', 'none'
  
  -- Notification settings
  email_notifications BOOLEAN DEFAULT TRUE,
  push_notifications BOOLEAN DEFAULT TRUE,
  chat_notifications BOOLEAN DEFAULT TRUE,
  digest_frequency VARCHAR(50) DEFAULT 'weekly', -- 'daily', 'weekly', 'never'
  
  -- Display settings
  show_read_receipts BOOLEAN DEFAULT TRUE,
  compact_mode BOOLEAN DEFAULT FALSE,
  
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 1.3 Chats Table

```sql
CREATE TABLE chats (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id_1 UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  user_id_2 UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  
  chat_type VARCHAR(50) DEFAULT 'direct', -- 'direct' or 'group'
  chat_name VARCHAR(255), -- For group chats
  
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_message_at TIMESTAMP
);

-- Composite unique index for direct chats (prevents duplicates)
CREATE UNIQUE INDEX idx_chats_direct ON chats(
  LEAST(user_id_1, user_id_2),
  GREATEST(user_id_1, user_id_2)
) WHERE chat_type = 'direct';

CREATE INDEX idx_chats_user ON chats(user_id_1);
CREATE INDEX idx_chats_user2 ON chats(user_id_2);
```

### 1.4 Messages Table

```sql
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  chat_id UUID NOT NULL REFERENCES chats(id) ON DELETE CASCADE,
  sender_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  
  message_text TEXT NOT NULL,
  
  -- File/Media support
  attachment_url TEXT, -- URL to file in cloud storage
  attachment_type VARCHAR(50), -- 'image', 'video', 'document', etc.
  
  -- Message status
  is_read BOOLEAN DEFAULT FALSE,
  read_at TIMESTAMP,
  is_edited BOOLEAN DEFAULT FALSE,
  edited_at TIMESTAMP,
  
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP -- Soft delete
);

CREATE INDEX idx_messages_chat ON messages(chat_id, created_at DESC);
CREATE INDEX idx_messages_sender ON messages(sender_id);
CREATE INDEX idx_messages_read ON messages(chat_id, is_read);
```

### 1.5 Authentication Tokens Table

```sql
CREATE TABLE refresh_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash VARCHAR(255) UNIQUE NOT NULL,
  
  -- Device/browser tracking (optional)
  user_agent TEXT,
  ip_address INET,
  
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP NOT NULL,
  revoked_at TIMESTAMP -- For logout
);

CREATE INDEX idx_refresh_tokens_user ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_expires ON refresh_tokens(expires_at);
```

---

## 2. BACKEND ARCHITECTURE (Node.js + Express)

### 2.1 Project Structure

```
backend/
├── config/
│   ├── database.js          // PostgreSQL connection
│   └── env.js               // Environment variables
├── middleware/
│   ├── auth.js              // JWT verification
│   ├── errorHandler.js      // Global error handler
│   └── logger.js            // Request logging
├── routes/
│   ├── auth.js              // Login, signup, logout
│   ├── users.js             // User profile endpoints
│   ├── chats.js             // Chat list, create chat
│   ├── messages.js          // Send, get, edit messages
│   └── settings.js          // User settings
├── controllers/
│   ├── authController.js
│   ├── userController.js
│   ├── chatController.js
│   ├── messageController.js
│   └── settingsController.js
├── utils/
│   ├── jwt.js               // JWT token creation/verification
│   ├── password.js          // Hashing, validation
│   └── file-upload.js       // Handle profile pics, attachments
├── db/
│   └── migrations/          // SQL schema setup
└── app.js                   // Main Express app
```

### 2.2 Main App Setup (app.js)

```javascript
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const pool = require('./config/database');
const errorHandler = require('./middleware/errorHandler');
const authMiddleware = require('./middleware/auth');

const app = express();

// Security & parsing
app.use(helmet());
app.use(cors({ origin: process.env.FRONTEND_URL }));
app.use(express.json({ limit: '50mb' }));
app.use(express.urlencoded({ limit: '50mb', extended: true }));

// Logging middleware
app.use(require('./middleware/logger'));

// ============== PUBLIC ROUTES (No Auth Required) ==============
app.use('/api/auth', require('./routes/auth'));

// ============== PROTECTED ROUTES (Auth Required) ==============
app.use(authMiddleware); // All routes below need valid JWT

app.use('/api/users', require('./routes/users'));
app.use('/api/chats', require('./routes/chats'));
app.use('/api/messages', require('./routes/messages'));
app.use('/api/settings', require('./routes/settings'));

// Health check
app.get('/api/health', (req, res) => {
  res.json({ status: 'OK', timestamp: new Date() });
});

// 404 handler
app.use((req, res) => {
  res.status(404).json({ error: 'Route not found' });
});

// Global error handler
app.use(errorHandler);

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});

module.exports = app;
```

### 2.3 Authentication Middleware (middleware/auth.js)

```javascript
const jwt = require('jsonwebtoken');

const authMiddleware = (req, res, next) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({ error: 'No token provided' });
    }

    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded; // { userId, email, iat, exp }
    next();
  } catch (error) {
    if (error.name === 'TokenExpiredError') {
      return res.status(401).json({ error: 'Token expired', code: 'TOKEN_EXPIRED' });
    }
    return res.status(403).json({ error: 'Invalid token' });
  }
};

module.exports = authMiddleware;
```

### 2.4 Auth Routes (routes/auth.js)

```javascript
const express = require('express');
const router = express.Router();
const authController = require('../controllers/authController');
const authMiddleware = require('../middleware/auth');

// PUBLIC
router.post('/signup', authController.signup);
router.post('/login', authController.login);
router.post('/refresh-token', authController.refreshToken);

// PROTECTED
router.post('/logout', authMiddleware, authController.logout);
router.get('/me', authMiddleware, authController.getCurrentUser);

module.exports = router;
```

### 2.5 Auth Controller (controllers/authController.js)

```javascript
const pool = require('../config/database');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');
const crypto = require('crypto');

// ============== SIGNUP ==============
exports.signup = async (req, res, next) => {
  try {
    const { email, username, password } = req.body;

    // Validation
    if (!email || !username || !password) {
      return res.status(400).json({ error: 'Missing required fields' });
    }
    if (password.length < 8) {
      return res.status(400).json({ error: 'Password must be at least 8 characters' });
    }

    // Check if user exists
    const existingUser = await pool.query(
      'SELECT id FROM users WHERE email = $1 OR username = $2',
      [email, username]
    );

    if (existingUser.rows.length > 0) {
      return res.status(409).json({ error: 'Email or username already exists' });
    }

    // Hash password
    const passwordHash = await bcrypt.hash(password, 12);

    // Create user
    const result = await pool.query(
      `INSERT INTO users (email, username, password_hash, created_at)
       VALUES ($1, $2, $3, NOW())
       RETURNING id, email, username, created_at`,
      [email, username, passwordHash]
    );

    const user = result.rows[0];

    // Create user settings
    await pool.query(
      'INSERT INTO user_settings (user_id) VALUES ($1)',
      [user.id]
    );

    // Generate tokens
    const accessToken = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET,
      { expiresIn: '15m' }
    );

    const refreshToken = jwt.sign(
      { userId: user.id },
      process.env.JWT_REFRESH_SECRET,
      { expiresIn: '7d' }
    );

    // Store refresh token hash in DB
    const tokenHash = crypto.createHash('sha256').update(refreshToken).digest('hex');
    await pool.query(
      'INSERT INTO refresh_tokens (user_id, token_hash, expires_at) VALUES ($1, $2, NOW() + INTERVAL \'7 days\')',
      [user.id, tokenHash]
    );

    return res.status(201).json({
      message: 'User created successfully',
      user: {
        id: user.id,
        email: user.email,
        username: user.username
      },
      accessToken,
      refreshToken
    });
  } catch (error) {
    next(error);
  }
};

// ============== LOGIN ==============
exports.login = async (req, res, next) => {
  try {
    const { email, password } = req.body;

    if (!email || !password) {
      return res.status(400).json({ error: 'Email and password required' });
    }

    // Get user
    const result = await pool.query(
      'SELECT id, email, username, password_hash, is_premium FROM users WHERE email = $1 AND deleted_at IS NULL',
      [email]
    );

    if (result.rows.length === 0) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }

    const user = result.rows[0];

    // Verify password
    const passwordMatch = await bcrypt.compare(password, user.password_hash);
    if (!passwordMatch) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }

    // Update last login
    await pool.query(
      'UPDATE users SET last_login = NOW() WHERE id = $1',
      [user.id]
    );

    // Generate tokens
    const accessToken = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET,
      { expiresIn: '15m' }
    );

    const refreshToken = jwt.sign(
      { userId: user.id },
      process.env.JWT_REFRESH_SECRET,
      { expiresIn: '7d' }
    );

    // Store refresh token
    const tokenHash = crypto.createHash('sha256').update(refreshToken).digest('hex');
    await pool.query(
      'INSERT INTO refresh_tokens (user_id, token_hash, expires_at) VALUES ($1, $2, NOW() + INTERVAL \'7 days\')',
      [user.id, tokenHash]
    );

    return res.json({
      message: 'Login successful',
      user: {
        id: user.id,
        email: user.email,
        username: user.username,
        is_premium: user.is_premium
      },
      accessToken,
      refreshToken
    });
  } catch (error) {
    next(error);
  }
};

// ============== REFRESH TOKEN ==============
exports.refreshToken = async (req, res, next) => {
  try {
    const { refreshToken } = req.body;

    if (!refreshToken) {
      return res.status(400).json({ error: 'Refresh token required' });
    }

    // Verify refresh token
    const decoded = jwt.verify(refreshToken, process.env.JWT_REFRESH_SECRET);

    // Check if token is in DB and not revoked
    const tokenHash = crypto.createHash('sha256').update(refreshToken).digest('hex');
    const tokenResult = await pool.query(
      'SELECT id FROM refresh_tokens WHERE user_id = $1 AND token_hash = $2 AND revoked_at IS NULL AND expires_at > NOW()',
      [decoded.userId, tokenHash]
    );

    if (tokenResult.rows.length === 0) {
      return res.status(401).json({ error: 'Refresh token invalid or expired' });
    }

    // Get user
    const userResult = await pool.query(
      'SELECT id, email FROM users WHERE id = $1',
      [decoded.userId]
    );

    if (userResult.rows.length === 0) {
      return res.status(401).json({ error: 'User not found' });
    }

    const user = userResult.rows[0];

    // Generate new access token
    const newAccessToken = jwt.sign(
      { userId: user.id, email: user.email },
      process.env.JWT_SECRET,
      { expiresIn: '15m' }
    );

    return res.json({
      accessToken: newAccessToken,
      refreshToken // Can also issue new refresh token here if desired
    });
  } catch (error) {
    next(error);
  }
};

// ============== LOGOUT ==============
exports.logout = async (req, res, next) => {
  try {
    const { refreshToken } = req.body;

    if (refreshToken) {
      const tokenHash = crypto.createHash('sha256').update(refreshToken).digest('hex');
      await pool.query(
        'UPDATE refresh_tokens SET revoked_at = NOW() WHERE user_id = $1 AND token_hash = $2',
        [req.user.userId, tokenHash]
      );
    }

    return res.json({ message: 'Logout successful' });
  } catch (error) {
    next(error);
  }
};

// ============== GET CURRENT USER ==============
exports.getCurrentUser = async (req, res, next) => {
  try {
    const result = await pool.query(
      `SELECT id, email, username, profile_picture_url, bio, is_premium, subscription_tier, theme
       FROM users 
       WHERE id = $1 AND deleted_at IS NULL`,
      [req.user.userId]
    );

    if (result.rows.length === 0) {
      return res.status(404).json({ error: 'User not found' });
    }

    return res.json({ user: result.rows[0] });
  } catch (error) {
    next(error);
  }
};
```

### 2.6 User Routes & Controller (routes/users.js)

```javascript
const express = require('express');
const router = express.Router();
const userController = require('../controllers/userController');
const authMiddleware = require('../middleware/auth');

// All routes protected
router.use(authMiddleware);

router.get('/profile/:username', userController.getUserProfile);
router.get('/profile', userController.getOwnProfile);
router.put('/profile', userController.updateProfile);
router.post('/profile-picture', userController.uploadProfilePicture);
router.get('/search', userController.searchUsers);

module.exports = router;
```

```javascript
// controllers/userController.js
const pool = require('../config/database');
const cloudinary = require('cloudinary').v2; // For image hosting

// ============== GET USER PROFILE (by username) ==============
exports.getUserProfile = async (req, res, next) => {
  try {
    const { username } = req.params;

    const result = await pool.query(
      `SELECT 
         id, username, email, profile_picture_url, bio, 
         is_premium, subscription_tier, created_at
       FROM users 
       WHERE username = $1 AND deleted_at IS NULL`,
      [username]
    );

    if (result.rows.length === 0) {
      return res.status(404).json({ error: 'User not found' });
    }

    return res.json({ user: result.rows[0] });
  } catch (error) {
    next(error);
  }
};

// ============== GET OWN PROFILE ==============
exports.getOwnProfile = async (req, res, next) => {
  try {
    const result = await pool.query(
      `SELECT 
         id, username, email, profile_picture_url, bio, 
         is_premium, subscription_tier, created_at, theme
       FROM users 
       WHERE id = $1 AND deleted_at IS NULL`,
      [req.user.userId]
    );

    if (result.rows.length === 0) {
      return res.status(404).json({ error: 'User not found' });
    }

    // Also get settings
    const settingsResult = await pool.query(
      'SELECT profile_public, allow_messages_from, email_notifications FROM user_settings WHERE user_id = $1',
      [req.user.userId]
    );

    return res.json({
      user: result.rows[0],
      settings: settingsResult.rows[0] || {}
    });
  } catch (error) {
    next(error);
  }
};

// ============== UPDATE PROFILE ==============
exports.updateProfile = async (req, res, next) => {
  try {
    const { username, bio, theme } = req.body;
    const userId = req.user.userId;

    // Check if username is taken (if changing)
    if (username) {
      const existing = await pool.query(
        'SELECT id FROM users WHERE username = $1 AND id != $2',
        [username, userId]
      );
      if (existing.rows.length > 0) {
        return res.status(409).json({ error: 'Username already taken' });
      }
    }

    const result = await pool.query(
      `UPDATE users 
       SET username = COALESCE($1, username),
           bio = COALESCE($2, bio),
           theme = COALESCE($3, theme),
           updated_at = NOW()
       WHERE id = $4
       RETURNING id, username, bio, profile_picture_url, is_premium, theme`,
      [username, bio, theme, userId]
    );

    return res.json({ user: result.rows[0], message: 'Profile updated' });
  } catch (error) {
    next(error);
  }
};

// ============== UPLOAD PROFILE PICTURE ==============
exports.uploadProfilePicture = async (req, res, next) => {
  try {
    if (!req.file) {
      return res.status(400).json({ error: 'No image provided' });
    }

    const userId = req.user.userId;

    // Upload to Cloudinary
    const uploadResult = await cloudinary.uploader.upload(req.file.path, {
      folder: `app/users/${userId}`,
      public_id: 'profile-pic',
      resource_type: 'auto'
    });

    // Update user record
    const result = await pool.query(
      'UPDATE users SET profile_picture_url = $1, updated_at = NOW() WHERE id = $2 RETURNING profile_picture_url',
      [uploadResult.secure_url, userId]
    );

    return res.json({
      message: 'Profile picture updated',
      profilePictureUrl: result.rows[0].profile_picture_url
    });
  } catch (error) {
    next(error);
  }
};

// ============== SEARCH USERS ==============
exports.searchUsers = async (req, res, next) => {
  try {
    const { query } = req.query;

    if (!query || query.length < 2) {
      return res.status(400).json({ error: 'Query must be at least 2 characters' });
    }

    const result = await pool.query(
      `SELECT id, username, profile_picture_url, bio, is_premium
       FROM users 
       WHERE (username ILIKE $1 OR email ILIKE $1) 
       AND deleted_at IS NULL
       LIMIT 10`,
      [`%${query}%`]
    );

    return res.json({ users: result.rows });
  } catch (error) {
    next(error);
  }
};
```

### 2.7 Chat Routes & Controller

```javascript
// routes/chats.js
const express = require('express');
const router = express.Router();
const chatController = require('../controllers/chatController');
const authMiddleware = require('../middleware/auth');

router.use(authMiddleware);

router.get('/', chatController.getUserChats);
router.post('/', chatController.createChat);
router.get('/:chatId', chatController.getChatDetails);
router.delete('/:chatId', chatController.deleteChat);

module.exports = router;
```

```javascript
// controllers/chatController.js
const pool = require('../config/database');

// ============== GET USER'S CHATS ==============
exports.getUserChats = async (req, res, next) => {
  try {
    const userId = req.user.userId;

    const result = await pool.query(
      `SELECT 
         c.id, c.chat_name, c.chat_type, c.created_at, c.last_message_at,
         CASE 
           WHEN c.user_id_1 = $1 THEN u2.username
           ELSE u1.username
         END as chat_partner_username,
         CASE 
           WHEN c.user_id_1 = $1 THEN u2.profile_picture_url
           ELSE u1.profile_picture_url
         END as chat_partner_picture,
         (SELECT message_text FROM messages WHERE chat_id = c.id ORDER BY created_at DESC LIMIT 1) as last_message,
         (SELECT COUNT(*) FROM messages WHERE chat_id = c.id AND is_read = FALSE AND sender_id != $1) as unread_count
       FROM chats c
       LEFT JOIN users u1 ON c.user_id_1 = u1.id
       LEFT JOIN users u2 ON c.user_id_2 = u2.id
       WHERE (c.user_id_1 = $1 OR c.user_id_2 = $1)
       ORDER BY c.last_message_at DESC NULLS LAST`,
      [userId]
    );

    return res.json({ chats: result.rows });
  } catch (error) {
    next(error);
  }
};

// ============== CREATE CHAT (or start DM) ==============
exports.createChat = async (req, res, next) => {
  try {
    const { otherUserId } = req.body;
    const userId = req.user.userId;

    if (!otherUserId) {
      return res.status(400).json({ error: 'otherUserId required' });
    }

    if (otherUserId === userId) {
      return res.status(400).json({ error: 'Cannot chat with yourself' });
    }

    // Check if user exists
    const userExists = await pool.query(
      'SELECT id FROM users WHERE id = $1',
      [otherUserId]
    );

    if (userExists.rows.length === 0) {
      return res.status(404).json({ error: 'User not found' });
    }

    // Check if chat already exists
    const existing = await pool.query(
      `SELECT id FROM chats 
       WHERE chat_type = 'direct' 
       AND ((user_id_1 = $1 AND user_id_2 = $2) OR (user_id_1 = $2 AND user_id_2 = $1))`,
      [userId, otherUserId]
    );

    if (existing.rows.length > 0) {
      return res.json({ 
        message: 'Chat already exists',
        chatId: existing.rows[0].id,
        isNew: false
      });
    }

    // Create new chat
    const result = await pool.query(
      `INSERT INTO chats (user_id_1, user_id_2, chat_type, created_at)
       VALUES ($1, $2, 'direct', NOW())
       RETURNING id`,
      [userId, otherUserId]
    );

    return res.status(201).json({
      message: 'Chat created',
      chatId: result.rows[0].id,
      isNew: true
    });
  } catch (error) {
    next(error);
  }
};

// ============== GET CHAT DETAILS & MESSAGES ==============
exports.getChatDetails = async (req, res, next) => {
  try {
    const { chatId } = req.params;
    const userId = req.user.userId;

    // Get chat (verify user is part of it)
    const chatResult = await pool.query(
      `SELECT * FROM chats 
       WHERE id = $1 
       AND (user_id_1 = $2 OR user_id_2 = $2)`,
      [chatId, userId]
    );

    if (chatResult.rows.length === 0) {
      return res.status(403).json({ error: 'Not authorized to view this chat' });
    }

    const chat = chatResult.rows[0];

    // Get messages (paginated, most recent first then reversed for display)
    const messagesResult = await pool.query(
      `SELECT 
         m.id, m.message_text, m.sender_id, m.created_at, m.is_read, 
         m.attachment_url, m.attachment_type,
         u.username, u.profile_picture_url
       FROM messages m
       LEFT JOIN users u ON m.sender_id = u.id
       WHERE m.chat_id = $1 AND m.deleted_at IS NULL
       ORDER BY m.created_at DESC
       LIMIT 50`,
      [chatId]
    );

    // Mark messages as read
    await pool.query(
      `UPDATE messages 
       SET is_read = TRUE, read_at = NOW()
       WHERE chat_id = $1 AND sender_id != $2 AND is_read = FALSE`,
      [chatId, userId]
    );

    // Get chat partner info
    const partnerId = chat.user_id_1 === userId ? chat.user_id_2 : chat.user_id_1;
    const partnerResult = await pool.query(
      `SELECT id, username, profile_picture_url, is_premium FROM users WHERE id = $1`,
      [partnerId]
    );

    return res.json({
      chat: {
        id: chat.id,
        type: chat.chat_type,
        chatPartner: partnerResult.rows[0]
      },
      messages: messagesResult.rows.reverse() // Reverse to show oldest first
    });
  } catch (error) {
    next(error);
  }
};
```

### 2.8 Settings Routes

```javascript
// routes/settings.js
const express = require('express');
const router = express.Router();
const settingsController = require('../controllers/settingsController');
const authMiddleware = require('../middleware/auth');

router.use(authMiddleware);

router.get('/', settingsController.getSettings);
router.put('/', settingsController.updateSettings);
router.post('/theme', settingsController.updateTheme);

module.exports = router;
```

```javascript
// controllers/settingsController.js
const pool = require('../config/database');

exports.getSettings = async (req, res, next) => {
  try {
    const result = await pool.query(
      'SELECT * FROM user_settings WHERE user_id = $1',
      [req.user.userId]
    );

    return res.json({ settings: result.rows[0] || {} });
  } catch (error) {
    next(error);
  }
};

exports.updateSettings = async (req, res, next) => {
  try {
    const { 
      profilePublic, allowMessagesFrom, emailNotifications, 
      pushNotifications, chatNotifications, digestFrequency 
    } = req.body;

    const result = await pool.query(
      `UPDATE user_settings 
       SET profile_public = COALESCE($1, profile_public),
           allow_messages_from = COALESCE($2, allow_messages_from),
           email_notifications = COALESCE($3, email_notifications),
           push_notifications = COALESCE($4, push_notifications),
           chat_notifications = COALESCE($5, chat_notifications),
           digest_frequency = COALESCE($6, digest_frequency),
           updated_at = NOW()
       WHERE user_id = $7
       RETURNING *`,
      [profilePublic, allowMessagesFrom, emailNotifications, pushNotifications, chatNotifications, digestFrequency, req.user.userId]
    );

    return res.json({ settings: result.rows[0], message: 'Settings updated' });
  } catch (error) {
    next(error);
  }
};

exports.updateTheme = async (req, res, next) => {
  try {
    const { theme } = req.body; // 'light' or 'dark'

    if (!['light', 'dark'].includes(theme)) {
      return res.status(400).json({ error: 'Invalid theme' });
    }

    await pool.query(
      'UPDATE users SET theme = $1, updated_at = NOW() WHERE id = $2',
      [theme, req.user.userId]
    );

    return res.json({ theme, message: 'Theme updated' });
  } catch (error) {
    next(error);
  }
};
```

---

## 3. FRONTEND ARCHITECTURE (React)

### 3.1 Project Structure

```
frontend/
├── src/
│   ├── pages/
│   │   ├── Landing.jsx       // /
│   │   ├── Auth.jsx          // /auth
│   │   ├── HomePage.jsx      // /home
│   │   ├── Profile.jsx       // /profile/:username
│   │   └── Settings.jsx      // /settings
│   ├── components/
│   │   ├── AuthForm.jsx      // Login/Signup toggle
│   │   ├── ChatList.jsx
│   │   ├── ChatWindow.jsx
│   │   ├── ProfileCard.jsx
│   │   └── SettingsPanels.jsx
│   ├── context/
│   │   ├── AuthContext.js    // Auth state & token management
│   │   └── AppContext.js     // Global app state
│   ├── hooks/
│   │   ├── useAuth.js
│   │   ├── useApi.js         // API calls with error handling
│   │   └── useLocalStorage.js
│   ├── services/
│   │   └── api.js            // Axios instance with interceptors
│   ├── App.jsx               // Router setup
│   └── index.js
└── .env
```

### 3.2 API Service (services/api.js)

```javascript
// services/api.js
import axios from 'axios';

const API_BASE = process.env.REACT_APP_API_URL || 'http://localhost:5000/api';

const api = axios.create({
  baseURL: API_BASE,
  headers: {
    'Content-Type': 'application/json'
  }
});

// Request interceptor - add access token
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('accessToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
}, (error) => {
  return Promise.reject(error);
});

// Response interceptor - handle token expiration
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      try {
        const refreshToken = localStorage.getItem('refreshToken');
        if (!refreshToken) throw new Error('No refresh token');

        const response = await axios.post(`${API_BASE}/auth/refresh-token`, {
          refreshToken
        });

        const { accessToken } = response.data;
        localStorage.setItem('accessToken', accessToken);

        // Retry original request
        originalRequest.headers.Authorization = `Bearer ${accessToken}`;
        return api(originalRequest);
      } catch (refreshError) {
        // Refresh failed - user needs to login again
        localStorage.removeItem('accessToken');
        localStorage.removeItem('refreshToken');
        localStorage.removeItem('user');
        window.location.href = '/auth';
        return Promise.reject(refreshError);
      }
    }

    return Promise.reject(error);
  }
);

export default api;
```

### 3.3 Auth Context (context/AuthContext.js)

```javascript
import React, { createContext, useState, useEffect } from 'react';
import api from '../services/api';

export const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [accessToken, setAccessToken] = useState(null);
  const [refreshToken, setRefreshToken] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Check if user is already logged in (on app load)
  useEffect(() => {
    const token = localStorage.getItem('accessToken');
    const userData = localStorage.getItem('user');

    if (token && userData) {
      setAccessToken(token);
      setRefreshToken(localStorage.getItem('refreshToken'));
      setUser(JSON.parse(userData));
    }

    setLoading(false);
  }, []);

  const signup = async (email, username, password) => {
    setError(null);
    try {
      const response = await api.post('/auth/signup', {
        email,
        username,
        password
      });

      const { accessToken: token, refreshToken: refToken, user: userData } = response.data;

      setAccessToken(token);
      setRefreshToken(refToken);
      setUser(userData);

      localStorage.setItem('accessToken', token);
      localStorage.setItem('refreshToken', refToken);
      localStorage.setItem('user', JSON.stringify(userData));

      return userData;
    } catch (err) {
      const errMsg = err.response?.data?.error || 'Signup failed';
      setError(errMsg);
      throw err;
    }
  };

  const login = async (email, password) => {
    setError(null);
    try {
      const response = await api.post('/auth/login', {
        email,
        password
      });

      const { accessToken: token, refreshToken: refToken, user: userData } = response.data;

      setAccessToken(token);
      setRefreshToken(refToken);
      setUser(userData);

      localStorage.setItem('accessToken', token);
      localStorage.setItem('refreshToken', refToken);
      localStorage.setItem('user', JSON.stringify(userData));

      return userData;
    } catch (err) {
      const errMsg = err.response?.data?.error || 'Login failed';
      setError(errMsg);
      throw err;
    }
  };

  const logout = async () => {
    try {
      await api.post('/auth/logout', {
        refreshToken
      });
    } catch (err) {
      console.error('Logout error:', err);
    } finally {
      setAccessToken(null);
      setRefreshToken(null);
      setUser(null);
      localStorage.removeItem('accessToken');
      localStorage.removeItem('refreshToken');
      localStorage.removeItem('user');
    }
  };

  const updateUserProfile = (updatedData) => {
    const updatedUser = { ...user, ...updatedData };
    setUser(updatedUser);
    localStorage.setItem('user', JSON.stringify(updatedUser));
  };

  return (
    <AuthContext.Provider
      value={{
        user,
        accessToken,
        refreshToken,
        loading,
        error,
        isAuthenticated: !!accessToken,
        signup,
        login,
        logout,
        updateUserProfile
      }}
    >
      {children}
    </AuthContext.Provider>
  );
};
```

### 3.4 useAuth Hook (hooks/useAuth.js)

```javascript
import { useContext } from 'react';
import { AuthContext } from '../context/AuthContext';

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
};
```

### 3.5 Router Setup (App.jsx)

```javascript
import React from 'react';
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider, useAuth } from './context/AuthContext';

import Landing from './pages/Landing';
import Auth from './pages/Auth';
import HomePage from './pages/HomePage';
import Profile from './pages/Profile';
import Settings from './pages/Settings';

// Protected Route Component
const ProtectedRoute = ({ children }) => {
  const { isAuthenticated, loading } = useAuth();

  if (loading) return <div>Loading...</div>;

  return isAuthenticated ? children : <Navigate to="/auth" />;
};

// Redirect if already logged in
const PublicRoute = ({ children }) => {
  const { isAuthenticated, loading } = useAuth();

  if (loading) return <div>Loading...</div>;

  return isAuthenticated ? <Navigate to="/home" /> : children;
};

function AppContent() {
  return (
    <Routes>
      {/* PUBLIC ROUTES */}
      <Route path="/" element={<PublicRoute><Landing /></PublicRoute>} />
      <Route path="/auth" element={<PublicRoute><Auth /></PublicRoute>} />

      {/* PROTECTED ROUTES */}
      <Route path="/home" element={<ProtectedRoute><HomePage /></ProtectedRoute>} />
      <Route path="/profile/:username" element={<ProtectedRoute><Profile /></ProtectedRoute>} />
      <Route path="/settings" element={<ProtectedRoute><Settings /></ProtectedRoute>} />

      {/* 404 */}
      <Route path="*" element={<Navigate to="/" />} />
    </Routes>
  );
}

export default function App() {
  return (
    <BrowserRouter>
      <AuthProvider>
        <AppContent />
      </AuthProvider>
    </BrowserRouter>
  );
}
```

### 3.6 Landing Page (pages/Landing.jsx)

```javascript
import React from 'react';
import { useAuth } from '../hooks/useAuth';
import { useNavigate } from 'react-router-dom';

const Landing = () => {
  const { isAuthenticated } = useAuth();
  const navigate = useNavigate();

  return (
    <div className="landing-page">
      <h1>Welcome to Our App</h1>
      <p>Connect with friends and share messages</p>

      {isAuthenticated ? (
        <button onClick={() => navigate('/home')} className="btn-primary">
          Open App
        </button>
      ) : (
        <>
          <button onClick={() => navigate('/auth')} className="btn-primary">
            Get Started
          </button>
          <p className="text-secondary">or sign up for an account</p>
        </>
      )}
    </div>
  );
};

export default Landing;
```

### 3.7 Auth Page (pages/Auth.jsx)

```javascript
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';

const Auth = () => {
  const [isLogin, setIsLogin] = useState(true);
  const [formData, setFormData] = useState({
    email: '',
    username: '',
    password: ''
  });
  const [error, setError] = useState(null);
  const [loading, setLoading] = useState(false);

  const { login, signup } = useAuth();
  const navigate = useNavigate();

  const handleChange = (e) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value
    });
    setError(null);
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    setError(null);

    try {
      if (isLogin) {
        await login(formData.email, formData.password);
      } else {
        await signup(formData.email, formData.username, formData.password);
      }
      navigate('/home');
    } catch (err) {
      setError(err.response?.data?.error || 'An error occurred');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="auth-container">
      <div className="auth-card">
        <div className="auth-tabs">
          <button
            className={`tab ${isLogin ? 'active' : ''}`}
            onClick={() => setIsLogin(true)}
          >
            Login
          </button>
          <button
            className={`tab ${!isLogin ? 'active' : ''}`}
            onClick={() => setIsLogin(false)}
          >
            Sign Up
          </button>
        </div>

        <form onSubmit={handleSubmit}>
          {!isLogin && (
            <div className="form-group">
              <label>Username</label>
              <input
                type="text"
                name="username"
                value={formData.username}
                onChange={handleChange}
                placeholder="Choose a username"
                required={!isLogin}
              />
            </div>
          )}

          <div className="form-group">
            <label>Email</label>
            <input
              type="email"
              name="email"
              value={formData.email}
              onChange={handleChange}
              placeholder="your@email.com"
              required
            />
          </div>

          <div className="form-group">
            <label>Password</label>
            <input
              type="password"
              name="password"
              value={formData.password}
              onChange={handleChange}
              placeholder="At least 8 characters"
              required
            />
          </div>

          {error && <div className="error-message">{error}</div>}

          <button
            type="submit"
            disabled={loading}
            className="btn-primary"
          >
            {loading ? 'Loading...' : isLogin ? 'Login' : 'Sign Up'}
          </button>
        </form>
      </div>
    </div>
  );
};

export default Auth;
```

### 3.8 HomePage (pages/HomePage.jsx)

```javascript
import React, { useState, useEffect } from 'react';
import { useAuth } from '../hooks/useAuth';
import ChatList from '../components/ChatList';
import ChatWindow from '../components/ChatWindow';
import api from '../services/api';

const HomePage = () => {
  const { user, logout } = useAuth();
  const [chats, setChats] = useState([]);
  const [selectedChat, setSelectedChat] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    loadChats();
  }, []);

  const loadChats = async () => {
    try {
      setLoading(true);
      const response = await api.get('/chats');
      setChats(response.data.chats);
    } catch (err) {
      console.error('Failed to load chats:', err);
    } finally {
      setLoading(false);
    }
  };

  const handleSelectChat = (chat) => {
    setSelectedChat(chat);
  };

  const handleStartNewChat = async (otherUserId) => {
    try {
      const response = await api.post('/chats', { otherUserId });
      if (response.data.isNew) {
        loadChats();
      }
      setSelectedChat({ id: response.data.chatId });
    } catch (err) {
      console.error('Failed to create chat:', err);
    }
  };

  return (
    <div className="home-page">
      <div className="sidebar">
        <div className="sidebar-header">
          <h2>Chats</h2>
          <div className="user-menu">
            <span>{user?.username}</span>
            <button onClick={logout}>Logout</button>
          </div>
        </div>

        {loading ? (
          <div>Loading chats...</div>
        ) : (
          <ChatList chats={chats} onSelectChat={handleSelectChat} selectedChat={selectedChat} />
        )}
      </div>

      <div className="main-content">
        {selectedChat ? (
          <ChatWindow
            chatId={selectedChat.id}
            chatPartner={selectedChat.chat_partner_username}
            onRefreshChats={loadChats}
          />
        ) : (
          <div className="empty-state">
            <p>Select a chat to start messaging</p>
          </div>
        )}
      </div>
    </div>
  );
};

export default HomePage;
```

### 3.9 ChatList Component

```javascript
import React from 'react';

const ChatList = ({ chats, onSelectChat, selectedChat }) => {
  return (
    <div className="chat-list">
      {chats.map((chat) => (
        <div
          key={chat.id}
          className={`chat-item ${selectedChat?.id === chat.id ? 'active' : ''}`}
          onClick={() => onSelectChat(chat)}
        >
          <img
            src={chat.chat_partner_picture || '/default-avatar.png'}
            alt={chat.chat_partner_username}
            className="avatar"
          />
          <div className="chat-info">
            <div className="chat-name">{chat.chat_partner_username}</div>
            <div className="chat-preview">
              {chat.last_message || 'No messages yet'}
            </div>
          </div>
          {chat.unread_count > 0 && (
            <div className="unread-badge">{chat.unread_count}</div>
          )}
        </div>
      ))}
    </div>
  );
};

export default ChatList;
```

### 3.10 ChatWindow Component

```javascript
import React, { useState, useEffect, useRef } from 'react';
import { useAuth } from '../hooks/useAuth';
import api from '../services/api';

const ChatWindow = ({ chatId, chatPartner, onRefreshChats }) => {
  const { user } = useAuth();
  const [messages, setMessages] = useState([]);
  const [newMessage, setNewMessage] = useState('');
  const [loading, setLoading] = useState(true);
  const messagesEndRef = useRef(null);

  useEffect(() => {
    loadMessages();
    // Optional: Set up polling or WebSocket for real-time messages
    const interval = setInterval(loadMessages, 3000);
    return () => clearInterval(interval);
  }, [chatId]);

  useEffect(() => {
    scrollToBottom();
  }, [messages]);

  const loadMessages = async () => {
    try {
      const response = await api.get(`/chats/${chatId}`);
      setMessages(response.data.messages);
      setLoading(false);
    } catch (err) {
      console.error('Failed to load messages:', err);
    }
  };

  const handleSendMessage = async (e) => {
    e.preventDefault();
    if (!newMessage.trim()) return;

    try {
      await api.post(`/messages`, {
        chatId,
        message: newMessage
      });
      setNewMessage('');
      loadMessages();
      onRefreshChats();
    } catch (err) {
      console.error('Failed to send message:', err);
    }
  };

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  if (loading) return <div>Loading messages...</div>;

  return (
    <div className="chat-window">
      <div className="chat-header">
        <h3>{chatPartner}</h3>
      </div>

      <div className="messages">
        {messages.map((msg) => (
          <div
            key={msg.id}
            className={`message ${msg.sender_id === user.id ? 'sent' : 'received'}`}
          >
            <div className="message-avatar">
              <img
                src={msg.profile_picture_url || '/default-avatar.png'}
                alt={msg.username}
              />
            </div>
            <div className="message-content">
              <div className="message-text">{msg.message_text}</div>
              <div className="message-time">
                {new Date(msg.created_at).toLocaleTimeString()}
              </div>
            </div>
          </div>
        ))}
        <div ref={messagesEndRef} />
      </div>

      <form onSubmit={handleSendMessage} className="message-input-form">
        <input
          type="text"
          value={newMessage}
          onChange={(e) => setNewMessage(e.target.value)}
          placeholder="Type a message..."
          className="message-input"
        />
        <button type="submit" className="btn-send">
          Send
        </button>
      </form>
    </div>
  );
};

export default ChatWindow;
```

---

## 4. AUTHENTICATION FLOW (Complete)

### Frontend Flow:
1. **User visits `/`** → Landing page checks auth
   - If logged in → Show "Open App" button
   - If not → Show "Get Started" button

2. **User clicks "Get Started"** → Redirects to `/auth`
   - Shows Login form by default
   - Can toggle to Signup

3. **Login Successful** → 
   - Store tokens in localStorage
   - Set AuthContext state
   - Redirect to `/home`

4. **User at `/home`** → 
   - Protected route checks auth
   - Loads chats, messages
   - Can chat, view profiles, settings

### Backend Validation:
- Every protected endpoint checks JWT token
- Token expires in 15 minutes
- Refresh token extends session for 7 days
- Auto-refresh happens transparently

---

## 5. DATA STORAGE FORMAT (IMPORTANT!)

### Profile Picture Storage:
Use **Cloudinary** (or similar) for images:
```javascript
// Instead of base64 in database
const pictureUrl = 'https://res.cloudinary.com/yourdomain/image/upload/v1234567890/profile.jpg';

// Store only the URL in database
users.profile_picture_url = pictureUrl;
```

### Profile Data (in users & user_settings tables):
```json
{
  "id": "uuid",
  "email": "user@email.com",
  "username": "john_doe",
  "profile_picture_url": "https://...",
  "bio": "Coffee lover & developer",
  "is_premium": true,
  "subscription_tier": "pro",
  "settings": {
    "theme": "dark",
    "notifications_enabled": true,
    "profile_public": true
  }
}
```

### Chat/Message Data:
```json
{
  "chats": [
    {
      "id": "uuid",
      "chat_partner_username": "jane_doe",
      "chat_partner_picture": "https://...",
      "last_message": "See you later!",
      "unread_count": 2,
      "last_message_at": "2024-01-15T10:30:00Z"
    }
  ],
  "messages": [
    {
      "id": "uuid",
      "message_text": "Hey, how are you?",
      "sender_id": "uuid",
      "username": "john_doe",
      "profile_picture_url": "https://...",
      "created_at": "2024-01-15T10:25:00Z",
      "is_read": true,
      "attachment_url": null
    }
  ]
}
```

---

## 6. ERROR HANDLING

### Common Errors:

**401 Unauthorized** → Token expired or invalid
- Frontend catches this in axios interceptor
- Auto-refreshes token or redirects to login

**403 Forbidden** → User not authorized for resource
- Check user ownership before operations

**409 Conflict** → Email/username already exists
- Return specific error for frontend validation

**400 Bad Request** → Validation failed
- Return field-specific errors

### Frontend Error Handling:
```javascript
try {
  await login(email, password);
} catch (error) {
  if (error.response?.status === 401) {
    setError('Invalid credentials');
  } else if (error.response?.status === 409) {
    setError('Email already in use');
  } else {
    setError('An unexpected error occurred');
  }
}
```

---

## KEY TAKEAWAYS

✅ **Database**: Normalized tables with proper indexes  
✅ **Backend**: Stateless API with JWT auth + refresh tokens  
✅ **Frontend**: Context-based state + protected routes  
✅ **Auth Flow**: Middleware checks on protected routes  
✅ **Data**: Store images as URLs, not base64  
✅ **Real-time**: Use polling or WebSocket for live messages  
✅ **Premium**: Check `is_premium` flag for feature gates  

---

**Next Steps:**
1. Set up PostgreSQL database and run migrations
2. Install dependencies and configure environment variables
3. Test API endpoints with Postman
4. Build UI components incrementally
5. Integrate WebSocket for real-time chats (Socket.io)
