# Data Model: User Authentication System

## Entity: User
- Fields:
  - id (uuid, primary key)
  - email (text, unique, normalized lowercase)
  - password_hash (text)
  - status (enum: active, locked, disabled)
  - failed_login_count (int, default 0)
  - lockout_until (timestamptz, nullable)
  - created_at (timestamptz)
  - updated_at (timestamptz)
- Validation:
  - email must be valid format and unique.
  - password_hash required for local auth users.
- Relationships:
  - one-to-many with Session
  - one-to-many with PasswordResetToken
  - one-to-many with AuthEvent

## Entity: Session
- Fields:
  - id (uuid, primary key)
  - user_id (uuid, foreign key -> User.id)
  - session_started_at (timestamptz)
  - session_expires_at (timestamptz, absolute 24h from start)
  - current_refresh_token_id (uuid, nullable, foreign key -> RefreshToken.id)
  - revoked_at (timestamptz, nullable)
  - created_at (timestamptz)
- Validation:
  - session_expires_at = session_started_at + 24h.
  - session invalid when revoked_at is set or now > session_expires_at.
- Relationships:
  - one-to-many with RefreshToken

## Entity: RefreshToken
- Fields:
  - id (uuid, primary key)
  - session_id (uuid, foreign key -> Session.id)
  - token_hash (text, unique)
  - issued_at (timestamptz)
  - expires_at (timestamptz, <= session_expires_at)
  - replaced_by_token_id (uuid, nullable, foreign key -> RefreshToken.id)
  - revoked_at (timestamptz, nullable)
- Validation:
  - token_hash required and unique.
  - on rotation, current token gets revoked_at and replaced_by_token_id.
- State transitions:
  - active -> rotated/revoked -> invalid

## Entity: PasswordResetToken
- Fields:
  - id (uuid, primary key)
  - user_id (uuid, foreign key -> User.id)
  - token_hash (text, unique)
  - issued_at (timestamptz)
  - expires_at (timestamptz, issued_at + 60m)
  - used_at (timestamptz, nullable)
  - invalidated_at (timestamptz, nullable)
- Validation:
  - expires_at fixed to 60 minutes after issued_at.
  - token is valid only if used_at is null, invalidated_at is null, and now <= expires_at.
- State transitions:
  - issued -> used or expired/invalidated

## Entity: AuthEvent
- Fields:
  - id (uuid, primary key)
  - user_id (uuid, nullable, foreign key -> User.id)
  - event_type (enum: register_success, login_success, login_failure, refresh_success, refresh_failure, reset_requested, reset_completed, lockout_applied)
  - occurred_at (timestamptz)
  - request_ip (inet, nullable)
  - user_agent (text, nullable)
  - metadata (jsonb)
- Validation:
  - event_type required.
  - occurred_at required.

## Derived Rules and Invariants
- Unknown-account login/reset responses are behaviorally generic and must not reveal account existence.
- Failed logins increase failed_login_count; progressive throttling and temporary lockout must be applied according to policy.
- Session hard-expiry at 24h always overrides refresh eligibility.
