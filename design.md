# Design Document: Personalized Yoga and Meditation Mobile Application

## Overview

This design document outlines the technical architecture for a comprehensive, AI-powered yoga and meditation mobile application targeting the Indian middle class. The system prioritizes offline-first functionality, multi-language support, family-friendly multi-profile management, and person-specific health safety.

### Design Goals

1. **Safety First**: Ensure users receive only safe recommendations based on their specific health conditions
2. **Accessibility**: Support 10 Indian languages with complete UI and audio translation
3. **Offline-First**: Core functionality must work without internet connectivity
4. **Performance**: Smooth operation on budget Android devices (2GB RAM minimum)
5. **Privacy**: Secure handling of sensitive health data with encryption
6. **Scalability**: Support for AI-generated content library expansion
7. **Engagement**: Gamification and progress tracking to maintain user motivation

### Technology Stack Recommendations

- **Mobile Framework**: React Native (cross-platform for future iOS support) or Flutter
- **Local Database**: SQLite with SQLCipher for encryption
- **State Management**: Redux or MobX for complex state handling
- **Media Playback**: ExoPlayer (Android) for video/audio with offline support
- **AI/ML**: TensorFlow Lite for on-device recommendations
- **Backend**: Node.js/Express or Python/FastAPI with PostgreSQL
- **Cloud Storage**: AWS S3 or Google Cloud Storage for content delivery
- **Authentication**: Firebase Auth or custom JWT-based system
- **Analytics**: Firebase Analytics with privacy controls
- **Localization**: i18next or react-intl for multi-language support



## Architecture

### High-Level Architecture

The application follows a layered architecture with offline-first principles:

```mermaid
graph TB
    subgraph "Mobile Application"
        UI[UI Layer - React Native/Flutter]
        BL[Business Logic Layer]
        DL[Data Layer]
        ML[ML/AI Layer]
        
        UI --> BL
        BL --> DL
        BL --> ML
        DL --> LocalDB[(Local SQLite DB)]
        DL --> FileStorage[Local File Storage]
        ML --> MLModels[TensorFlow Lite Models]
    end
    
    subgraph "Backend Services"
        API[REST API Gateway]
        ContentService[Content Management Service]
        UserService[User Service]
        AnalyticsService[Analytics Service]
        
        API --> ContentService
        API --> UserService
        API --> AnalyticsService
        
        ContentService --> ContentDB[(Content Database)]
        UserService --> UserDB[(User Database)]
        ContentService --> CDN[CDN - Media Storage]
    end
    
    UI -.Sync when online.-> API
    DL -.Backup/Restore.-> API
    
    style LocalDB fill:#e1f5ff
    style FileStorage fill:#e1f5ff
    style MLModels fill:#ffe1f5
```

### Offline-First Architecture

The application implements a sync-when-available pattern:

1. **Local-First Operations**: All user interactions write to local database immediately
2. **Background Sync**: When connectivity is available, sync queue processes pending operations
3. **Conflict Resolution**: Last-write-wins with timestamp-based conflict resolution
4. **Content Caching**: Downloaded content stored locally with version tracking
5. **Optimistic UI**: UI updates immediately, syncs in background

### Multi-Profile Data Isolation

Each profile maintains completely separate data spaces:

```mermaid
graph LR
    Device[Device Storage] --> P1[Profile 1 Data]
    Device --> P2[Profile 2 Data]
    Device --> P3[Profile 3 Data]
    Device --> Shared[Shared Content Cache]
    
    P1 --> P1DB[(Profile 1 DB)]
    P2 --> P2DB[(Profile 2 DB)]
    P3 --> P3DB[(Profile 3 DB)]
    
    P1 -.reads.-> Shared
    P2 -.reads.-> Shared
    P3 -.reads.-> Shared
    
    style P1DB fill:#ffcccc
    style P2DB fill:#ccffcc
    style P3DB fill:#ccccff
    style Shared fill:#ffffcc
```



## Components and Interfaces

### Core Components

#### 1. Profile Manager

**Responsibility**: Manages user profiles, authentication, and profile switching.

**Key Methods**:
```typescript
interface ProfileManager {
  createProfile(profileData: ProfileData): Promise<Profile>
  switchProfile(profileId: string, pin?: string): Promise<void>
  updateProfile(profileId: string, updates: Partial<ProfileData>): Promise<Profile>
  deleteProfile(profileId: string): Promise<void>
  listProfiles(): Promise<Profile[]>
  getCurrentProfile(): Profile | null
  validateProfileLimit(): boolean // Max 6 profiles
  exportProfileData(profileId: string): Promise<ExportData>
}

interface ProfileData {
  name: string
  age: number
  gender: 'male' | 'female' | 'other'
  height: number // cm
  weight: number // kg
  medicalConditions: string[]
  medications: string[]
  painAreas: PainArea[]
  injuries: string[]
  isPregnant: boolean
  fitnessLevel: 'beginner' | 'intermediate' | 'advanced'
  wellnessGoals: string[]
  availableTime: number // minutes
  preferredPracticeTime: string // HH:MM format
  physicalLimitations: string[]
  preferredLanguage: SupportedLanguage
  pinProtection?: string // hashed PIN
}

interface Profile {
  id: string
  data: ProfileData
  createdAt: Date
  updatedAt: Date
  bmi: number // calculated
  contraindications: string[] // calculated from medical conditions
}
```

#### 2. Health Tracker

**Responsibility**: Tracks all health metrics, pain levels, and progress data.

**Key Methods**:
```typescript
interface HealthTracker {
  logPainLevel(bodyPart: BodyPart, intensity: number, frequency: PainFrequency): Promise<void>
  logHealthMetric(metric: HealthMetricType, value: number): Promise<void>
  logPracticeSession(session: PracticeSessionLog): Promise<void>
  getMetricHistory(metric: HealthMetricType, timeRange: TimeRange): Promise<MetricData[]>
  getPainMap(date?: Date): Promise<PainMapData>
  calculatePainReduction(bodyPart: BodyPart, baselineDate: Date): Promise<number>
  getStreakCount(): Promise<number>
  getTotalPracticeTime(): Promise<number>
  generateProgressReport(timeRange: TimeRange): Promise<ProgressReport>
}

interface PainArea {
  bodyPart: BodyPart
  intensity: number // 0-10
  frequency: 'constant' | 'frequent' | 'occasional' | 'rare'
  notes?: string
}

interface PracticeSessionLog {
  sessionId: string
  startTime: Date
  endTime: Date
  duration: number // minutes
  sessionType: 'yoga' | 'meditation' | 'breathing'
  posesCompleted: string[]
  posesSkipped: string[]
  difficulty: 'beginner' | 'intermediate' | 'advanced'
  caloriesBurned: number
  prePainLevels: Map<BodyPart, number>
  postPainLevels: Map<BodyPart, number>
  rating?: number // 1-5 stars
  feedback?: string
}

type HealthMetricType = 'sleep' | 'stress' | 'mood' | 'energy' | 'flexibility' | 'balance' | 'weight'
type BodyPart = 'neck' | 'shoulders' | 'upper_back' | 'lower_back' | 'hips' | 'knees' | 'ankles' | 'wrists' | 'elbows'
```

#### 3. AI Recommendation Engine

**Responsibility**: Generates personalized practice recommendations based on user profile and historical data.

**Key Methods**:
```typescript
interface AIRecommendationEngine {
  generatePracticePlan(profileId: string, duration: number): Promise<PracticePlan>
  adaptDifficulty(profileId: string): Promise<DifficultyLevel>
  recommendRestDay(profileId: string): Promise<boolean>
  filterContraindications(poses: Pose[], profileId: string): Promise<Pose[]>
  suggestModifications(pose: Pose, profileId: string): Promise<PoseModification[]>
  analyzeProgressAndAdjust(profileId: string): Promise<void>
  predictHealthImprovement(profileId: string, goal: string): Promise<PredictionResult>
}

interface PracticePlan {
  id: string
  duration: number
  difficulty: DifficultyLevel
  poses: PoseSequence[]
  warmup: PoseSequence[]
  cooldown: PoseSequence[]
  meditation?: MeditationSession
  estimatedCalories: number
  targetedBenefits: string[]
  safetyNotes: string[]
}

interface PoseSequence {
  pose: Pose
  duration: number // seconds
  repetitions?: number
  side?: 'left' | 'right' | 'both'
  transitionTime: number
  modifications: PoseModification[]
  breathingPattern: BreathingPattern
}

interface Pose {
  id: string
  name: Record<SupportedLanguage, string>
  sanskritName: string
  category: PoseCategory
  difficulty: DifficultyLevel
  benefits: string[]
  contraindications: string[]
  targetedBodyParts: BodyPart[]
  videoUrls: {
    front: string
    side: string
    back: string
  }
  imageUrls: string[]
  alignmentCues: Record<SupportedLanguage, string[]>
  safetyTips: Record<SupportedLanguage, string[]>
}

type PoseCategory = 'standing' | 'seated' | 'supine' | 'prone' | 'inversion' | 'balance' | 'twist' | 'backbend' | 'forward_fold'
type DifficultyLevel = 'beginner' | 'intermediate' | 'advanced'
```



#### 4. Content Manager

**Responsibility**: Manages content library, downloads, caching, and versioning.

**Key Methods**:
```typescript
interface ContentManager {
  fetchContentCatalog(): Promise<ContentCatalog>
  downloadContent(contentId: string, type: ContentType): Promise<void>
  deleteDownloadedContent(contentId: string): Promise<void>
  getDownloadedContent(): Promise<DownloadedContent[]>
  checkContentUpdates(): Promise<ContentUpdate[]>
  updateContent(contentId: string): Promise<void>
  getContentByCategory(category: string): Promise<Content[]>
  searchContent(query: string, filters: SearchFilters): Promise<Content[]>
  getStorageUsage(): Promise<StorageInfo>
  cacheFrequentContent(): Promise<void>
}

interface ContentCatalog {
  poses: Pose[]
  sessions: PracticeSession[]
  meditations: MeditationSession[]
  articles: Article[]
  breathingExercises: BreathingExercise[]
  lastUpdated: Date
  version: string
}

interface DownloadedContent {
  contentId: string
  type: ContentType
  size: number // bytes
  downloadedAt: Date
  version: string
  localPath: string
}

type ContentType = 'video' | 'audio' | 'image' | 'text'

interface SearchFilters {
  difficulty?: DifficultyLevel
  duration?: { min: number; max: number }
  category?: string
  bodyPart?: BodyPart
  benefit?: string
}
```

#### 5. Localization Manager

**Responsibility**: Handles multi-language support, translations, and voice synthesis.

**Key Methods**:
```typescript
interface LocalizationManager {
  setLanguage(language: SupportedLanguage): Promise<void>
  getCurrentLanguage(): SupportedLanguage
  translate(key: string, params?: Record<string, any>): string
  getVoiceOptions(language: SupportedLanguage): Promise<VoiceOption[]>
  setVoicePreference(voiceId: string): Promise<void>
  synthesizeSpeech(text: string, language: SupportedLanguage): Promise<AudioBuffer>
  getLocalizedContent(contentId: string): Promise<LocalizedContent>
}

type SupportedLanguage = 'hi' | 'en' | 'ta' | 'te' | 'bn' | 'mr' | 'gu' | 'kn' | 'ml' | 'pa'

interface VoiceOption {
  id: string
  language: SupportedLanguage
  gender: 'male' | 'female'
  name: string
  sampleUrl: string
}

interface LocalizedContent {
  language: SupportedLanguage
  text: string
  audioUrl?: string
  voiceId?: string
}
```

#### 6. Practice Session Controller

**Responsibility**: Manages active practice sessions, playback, and real-time guidance.

**Key Methods**:
```typescript
interface PracticeSessionController {
  startSession(planId: string): Promise<void>
  pauseSession(): Promise<void>
  resumeSession(): Promise<void>
  skipPose(): Promise<void>
  endSession(): Promise<SessionSummary>
  getCurrentPose(): Promise<PoseSequence | null>
  getSessionProgress(): Promise<SessionProgress>
  logPainDuringSession(bodyPart: BodyPart, intensity: number): Promise<void>
  adjustVolume(voiceVolume: number, musicVolume: number): Promise<void>
  enableSubtitles(enabled: boolean): Promise<void>
}

interface SessionProgress {
  currentPoseIndex: number
  totalPoses: number
  elapsedTime: number
  remainingTime: number
  posesCompleted: string[]
  posesSkipped: string[]
}

interface SessionSummary {
  sessionId: string
  totalDuration: number
  posesCompleted: number
  posesSkipped: number
  caloriesBurned: number
  averageHeartRate?: number
  completionPercentage: number
}
```

#### 7. Gamification Engine

**Responsibility**: Manages achievements, badges, streaks, and leaderboards.

**Key Methods**:
```typescript
interface GamificationEngine {
  checkAchievements(profileId: string): Promise<Achievement[]>
  awardBadge(profileId: string, badgeId: string): Promise<void>
  getEarnedBadges(profileId: string): Promise<Badge[]>
  getAllBadges(): Promise<Badge[]>
  updateStreak(profileId: string): Promise<number>
  getLeaderboard(scope: 'family' | 'global'): Promise<LeaderboardEntry[]>
  celebrateMilestone(milestone: Milestone): Promise<void>
  getDailyMotivation(): Promise<string>
}

interface Achievement {
  id: string
  badgeId: string
  earnedAt: Date
  title: Record<SupportedLanguage, string>
  description: Record<SupportedLanguage, string>
}

interface Badge {
  id: string
  name: Record<SupportedLanguage, string>
  description: Record<SupportedLanguage, string>
  iconUrl: string
  category: 'streak' | 'practice_time' | 'meditation' | 'poses_mastered' | 'goals'
  requirement: string
  isEarned: boolean
}

interface LeaderboardEntry {
  profileName: string // anonymized
  rank: number
  totalPracticeTime: number
  currentStreak: number
  badgesEarned: number
}

interface Milestone {
  type: 'streak' | 'practice_time' | 'goal_achieved' | 'pose_mastered'
  value: number
  title: string
  celebrationAnimation: string
}
```



#### 8. Sync Manager

**Responsibility**: Handles data synchronization between local storage and backend.

**Key Methods**:
```typescript
interface SyncManager {
  syncNow(): Promise<SyncResult>
  enableAutoSync(enabled: boolean): Promise<void>
  getSyncStatus(): Promise<SyncStatus>
  resolveSyncConflicts(conflicts: SyncConflict[]): Promise<void>
  queueOperation(operation: SyncOperation): Promise<void>
  getQueuedOperations(): Promise<SyncOperation[]>
  uploadBackup(): Promise<void>
  downloadBackup(backupId: string): Promise<void>
  getBackupHistory(): Promise<Backup[]>
}

interface SyncResult {
  success: boolean
  itemsSynced: number
  conflicts: SyncConflict[]
  errors: SyncError[]
  timestamp: Date
}

interface SyncStatus {
  lastSyncTime: Date | null
  isSyncing: boolean
  pendingOperations: number
  autoSyncEnabled: boolean
  nextScheduledSync: Date | null
}

interface SyncOperation {
  id: string
  type: 'create' | 'update' | 'delete'
  entity: string
  data: any
  timestamp: Date
  retryCount: number
}

interface SyncConflict {
  operationId: string
  localVersion: any
  remoteVersion: any
  conflictType: 'update_conflict' | 'delete_conflict'
}
```

#### 9. Notification Manager

**Responsibility**: Manages reminders, notifications, and alerts.

**Key Methods**:
```typescript
interface NotificationManager {
  scheduleReminder(reminder: Reminder): Promise<string>
  cancelReminder(reminderId: string): Promise<void>
  updateReminder(reminderId: string, updates: Partial<Reminder>): Promise<void>
  getActiveReminders(profileId: string): Promise<Reminder[]>
  snoozeReminder(reminderId: string, duration: number): Promise<void>
  sendNotification(notification: Notification): Promise<void>
  checkPermissions(): Promise<boolean>
  requestPermissions(): Promise<boolean>
}

interface Reminder {
  id: string
  profileId: string
  time: string // HH:MM format
  days: DayOfWeek[]
  message: string
  enabled: boolean
  soundEnabled: boolean
  vibrationEnabled: boolean
}

type DayOfWeek = 'monday' | 'tuesday' | 'wednesday' | 'thursday' | 'friday' | 'saturday' | 'sunday'

interface Notification {
  title: string
  body: string
  type: 'reminder' | 'achievement' | 'streak_break' | 'encouragement' | 'safety_alert'
  priority: 'low' | 'normal' | 'high'
  actionButtons?: NotificationAction[]
}

interface NotificationAction {
  id: string
  label: string
  action: string
}
```

#### 10. Analytics Tracker

**Responsibility**: Collects anonymized usage analytics for app improvement.

**Key Methods**:
```typescript
interface AnalyticsTracker {
  trackEvent(event: AnalyticsEvent): Promise<void>
  trackScreenView(screenName: string): Promise<void>
  trackError(error: Error, context: string): Promise<void>
  setUserConsent(consent: boolean): Promise<void>
  getUserConsent(): Promise<boolean>
  flushEvents(): Promise<void>
}

interface AnalyticsEvent {
  category: string
  action: string
  label?: string
  value?: number
  timestamp: Date
  profileId?: string // anonymized
}
```



## Data Models

### Database Schema

The application uses SQLite with separate database files per profile for data isolation.

#### Profile Database Schema

```sql
-- Profiles Table (shared across all profiles)
CREATE TABLE profiles (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  age INTEGER NOT NULL CHECK(age >= 15 AND age <= 100),
  gender TEXT CHECK(gender IN ('male', 'female', 'other')),
  height REAL NOT NULL CHECK(height >= 50 AND height <= 250),
  weight REAL NOT NULL CHECK(weight >= 20 AND weight <= 300),
  bmi REAL GENERATED ALWAYS AS (weight / ((height / 100) * (height / 100))) STORED,
  is_pregnant BOOLEAN DEFAULT 0,
  fitness_level TEXT CHECK(fitness_level IN ('beginner', 'intermediate', 'advanced')),
  available_time INTEGER,
  preferred_practice_time TEXT,
  preferred_language TEXT NOT NULL,
  pin_hash TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Medical Conditions (per profile)
CREATE TABLE medical_conditions (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  condition_name TEXT NOT NULL,
  severity TEXT CHECK(severity IN ('mild', 'moderate', 'severe')),
  diagnosed_date DATE,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Medications (per profile)
CREATE TABLE medications (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  medication_name TEXT NOT NULL,
  dosage TEXT,
  started_date DATE,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Pain Areas (per profile)
CREATE TABLE pain_areas (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  body_part TEXT NOT NULL,
  intensity INTEGER CHECK(intensity >= 0 AND intensity <= 10),
  frequency TEXT CHECK(frequency IN ('constant', 'frequent', 'occasional', 'rare')),
  notes TEXT,
  logged_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Injuries (per profile)
CREATE TABLE injuries (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  injury_description TEXT NOT NULL,
  injury_date DATE,
  recovery_status TEXT CHECK(recovery_status IN ('active', 'recovering', 'recovered')),
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Physical Limitations (per profile)
CREATE TABLE physical_limitations (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  limitation_description TEXT NOT NULL,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Wellness Goals (per profile)
CREATE TABLE wellness_goals (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  goal_type TEXT NOT NULL,
  goal_description TEXT,
  target_date DATE,
  current_progress REAL DEFAULT 0,
  status TEXT CHECK(status IN ('active', 'achieved', 'abandoned')) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Practice Sessions (per profile)
CREATE TABLE practice_sessions (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  session_type TEXT CHECK(session_type IN ('yoga', 'meditation', 'breathing')),
  plan_id TEXT,
  start_time TIMESTAMP NOT NULL,
  end_time TIMESTAMP,
  duration INTEGER, -- minutes
  difficulty TEXT,
  calories_burned REAL,
  completion_percentage REAL,
  rating INTEGER CHECK(rating >= 1 AND rating <= 5),
  feedback TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Session Poses (per profile)
CREATE TABLE session_poses (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL,
  pose_id TEXT NOT NULL,
  pose_order INTEGER,
  duration INTEGER, -- seconds
  completed BOOLEAN DEFAULT 1,
  skipped BOOLEAN DEFAULT 0,
  FOREIGN KEY (session_id) REFERENCES practice_sessions(id) ON DELETE CASCADE
);

-- Health Metrics (per profile)
CREATE TABLE health_metrics (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  metric_type TEXT NOT NULL,
  value REAL NOT NULL,
  logged_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  notes TEXT,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Achievements (per profile)
CREATE TABLE achievements (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  badge_id TEXT NOT NULL,
  earned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Favorites (per profile)
CREATE TABLE favorites (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  content_id TEXT NOT NULL,
  content_type TEXT CHECK(content_type IN ('pose', 'session', 'meditation', 'article')),
  added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Custom Practice Sequences (per profile)
CREATE TABLE custom_sequences (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  name TEXT NOT NULL,
  description TEXT,
  total_duration INTEGER,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Custom Sequence Poses (per profile)
CREATE TABLE custom_sequence_poses (
  id TEXT PRIMARY KEY,
  sequence_id TEXT NOT NULL,
  pose_id TEXT NOT NULL,
  pose_order INTEGER,
  duration INTEGER,
  FOREIGN KEY (sequence_id) REFERENCES custom_sequences(id) ON DELETE CASCADE
);

-- Reminders (per profile)
CREATE TABLE reminders (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  time TEXT NOT NULL,
  days TEXT NOT NULL, -- JSON array of days
  message TEXT,
  enabled BOOLEAN DEFAULT 1,
  sound_enabled BOOLEAN DEFAULT 1,
  vibration_enabled BOOLEAN DEFAULT 1,
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Downloaded Content (shared)
CREATE TABLE downloaded_content (
  id TEXT PRIMARY KEY,
  content_id TEXT NOT NULL UNIQUE,
  content_type TEXT NOT NULL,
  size INTEGER,
  local_path TEXT NOT NULL,
  version TEXT,
  downloaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Sync Queue (per profile)
CREATE TABLE sync_queue (
  id TEXT PRIMARY KEY,
  profile_id TEXT NOT NULL,
  operation_type TEXT CHECK(operation_type IN ('create', 'update', 'delete')),
  entity_type TEXT NOT NULL,
  entity_id TEXT NOT NULL,
  data TEXT, -- JSON
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  retry_count INTEGER DEFAULT 0,
  status TEXT CHECK(status IN ('pending', 'processing', 'completed', 'failed')) DEFAULT 'pending',
  FOREIGN KEY (profile_id) REFERENCES profiles(id) ON DELETE CASCADE
);

-- Contraindications Cache (shared)
CREATE TABLE contraindications (
  id TEXT PRIMARY KEY,
  condition_name TEXT NOT NULL,
  contraindicated_poses TEXT NOT NULL, -- JSON array
  severity TEXT,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```



### Content Metadata Schema

Content metadata is stored separately and synced from backend:

```sql
-- Poses (shared content)
CREATE TABLE poses (
  id TEXT PRIMARY KEY,
  sanskrit_name TEXT NOT NULL,
  category TEXT NOT NULL,
  difficulty TEXT NOT NULL,
  duration_default INTEGER,
  benefits TEXT, -- JSON array
  contraindications TEXT, -- JSON array
  targeted_body_parts TEXT, -- JSON array
  video_front_url TEXT,
  video_side_url TEXT,
  video_back_url TEXT,
  image_urls TEXT, -- JSON array
  version TEXT,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Pose Translations (shared content)
CREATE TABLE pose_translations (
  id TEXT PRIMARY KEY,
  pose_id TEXT NOT NULL,
  language TEXT NOT NULL,
  name TEXT NOT NULL,
  description TEXT,
  alignment_cues TEXT, -- JSON array
  safety_tips TEXT, -- JSON array
  FOREIGN KEY (pose_id) REFERENCES poses(id) ON DELETE CASCADE,
  UNIQUE(pose_id, language)
);

-- Practice Sessions (shared content)
CREATE TABLE practice_session_templates (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  duration INTEGER NOT NULL,
  difficulty TEXT NOT NULL,
  category TEXT,
  video_url TEXT,
  audio_url TEXT,
  description TEXT,
  targeted_benefits TEXT, -- JSON array
  version TEXT,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Meditation Sessions (shared content)
CREATE TABLE meditation_templates (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  duration INTEGER NOT NULL,
  purpose TEXT,
  audio_url TEXT,
  background_sound TEXT,
  description TEXT,
  version TEXT,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Articles (shared content)
CREATE TABLE articles (
  id TEXT PRIMARY KEY,
  category TEXT NOT NULL,
  image_url TEXT,
  published_at TIMESTAMP,
  version TEXT,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Article Translations (shared content)
CREATE TABLE article_translations (
  id TEXT PRIMARY KEY,
  article_id TEXT NOT NULL,
  language TEXT NOT NULL,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  author TEXT,
  FOREIGN KEY (article_id) REFERENCES articles(id) ON DELETE CASCADE,
  UNIQUE(article_id, language)
);

-- Badges (shared content)
CREATE TABLE badges (
  id TEXT PRIMARY KEY,
  category TEXT NOT NULL,
  requirement_type TEXT NOT NULL,
  requirement_value INTEGER,
  icon_url TEXT NOT NULL,
  version TEXT,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Badge Translations (shared content)
CREATE TABLE badge_translations (
  id TEXT PRIMARY KEY,
  badge_id TEXT NOT NULL,
  language TEXT NOT NULL,
  name TEXT NOT NULL,
  description TEXT NOT NULL,
  FOREIGN KEY (badge_id) REFERENCES badges(id) ON DELETE CASCADE,
  UNIQUE(badge_id, language)
);
```

### File Storage Structure

```
/app_data/
  /profiles/
    /{profile_id}/
      /database/
        profile.db (encrypted with SQLCipher)
      /exports/
        health_report_2024_01.pdf
        data_export.json
  /content/
    /videos/
      /poses/
        {pose_id}_front.mp4
        {pose_id}_side.mp4
        {pose_id}_back.mp4
      /sessions/
        {session_id}.mp4
    /audio/
      /meditations/
        {meditation_id}_{language}.mp3
      /voice_guidance/
        {language}_{voice_id}/
          pose_instructions/
            {pose_id}.mp3
    /images/
      /poses/
        {pose_id}_1.jpg
        {pose_id}_2.jpg
      /badges/
        {badge_id}.png
    /cache/
      thumbnails/
      temp/
  /ml_models/
    recommendation_model.tflite
    pose_classification_model.tflite (future)
  /shared/
    content_metadata.db
    contraindications.db
```



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection and Consolidation

After analyzing all 200+ acceptance criteria, many properties can be consolidated to eliminate redundancy:

- Input validation properties (age, height, weight) can be combined into a single validation property
- Health metrics tracking properties can be consolidated into a general metric persistence property
- Profile data isolation properties can be combined
- Content availability properties (videos, audio, images) can be consolidated
- Language support properties can be combined where they test the same underlying mechanism

The following properties represent the unique, non-redundant correctness guarantees for the system:

### Core Data Integrity Properties

**Property 1: Profile Data Validation**
*For any* profile creation or update with age, height, or weight values, the system should accept values within valid ranges (age: 15-100, height: 50-250cm, weight: 20-300kg) and reject values outside these ranges.
**Validates: Requirements 1.6, 1.7, 1.8**

**Property 2: BMI Calculation Correctness**
*For any* profile with valid height and weight, the calculated BMI should equal weight_kg / (height_m)^2 within 0.01 precision.
**Validates: Requirements 1.4**

**Property 3: Profile Data Encryption**
*For any* profile with sensitive health information (medical conditions, medications, pain data), the data stored on disk should be encrypted and not readable without decryption.
**Validates: Requirements 1.5, 14.1**

**Property 4: Profile Limit Enforcement**
*For any* device, creating up to 6 profiles should succeed, and attempting to create a 7th profile should fail with an appropriate error.
**Validates: Requirements 2.1**

**Property 5: Profile Data Isolation**
*For any* two distinct profiles A and B, data written to profile A (health metrics, practice sessions, pain logs) should never be accessible when profile B is active.
**Validates: Requirements 2.2**

**Property 6: Profile Deletion Completeness**
*For any* profile that is deleted, all associated data (health metrics, sessions, pain logs, goals, favorites) should be permanently removed and unrecoverable.
**Validates: Requirements 2.7**

### Safety and Contraindication Properties

**Property 7: Contraindication Filtering**
*For any* user profile with medical conditions or injuries, the recommendation engine should never suggest poses that are contraindicated for those specific conditions.
**Validates: Requirements 1.2, 6.2**

**Property 8: High Pain Safety Response**
*For any* pain report with intensity >= 8, the system should immediately trigger a safety alert recommending stopping practice and consulting a healthcare professional.
**Validates: Requirements 22.1**

**Property 9: Child Content Filtering**
*For any* profile with age < 18, the available content library should contain only age-appropriate practices and exclude advanced or risky poses.
**Validates: Requirements 2.3**

**Property 10: Pregnancy Safety Filtering**
*For any* profile with pregnancy status enabled, the recommendation engine should exclude all poses contraindicated during pregnancy.
**Validates: Requirements 22.4**

### Multi-Language Properties

**Property 11: Complete Language Translation**
*For any* supported language (Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi), all UI elements, pose names, and instructions should have translations available.
**Validates: Requirements 3.1, 3.2**

**Property 12: Language-Audio Synchronization**
*For any* practice session started in a specific language, the voice guidance audio should be in that same language and synchronized with the video demonstration.
**Validates: Requirements 3.3, 11.1**

**Property 13: Voice Options Availability**
*For any* supported language, there should be at least 2 voice options (different genders or styles) available for audio guidance.
**Validates: Requirements 3.4**

**Property 14: Language Persistence**
*For any* language selection, after app restart, the same language should remain active without reverting to default.
**Validates: Requirements 3.8**

### Content Library Properties

**Property 15: Multi-Angle Video Availability**
*For any* yoga pose in the content library, there should be at least 3 video demonstrations from different camera angles (front, side, back).
**Validates: Requirements 4.1**

**Property 16: Pose Metadata Completeness**
*For any* yoga pose in the content library, the pose should have non-empty values for name, benefits, safety tips, contraindications, and targeted body parts.
**Validates: Requirements 4.5**

**Property 17: Content Difficulty Categorization**
*For any* content item (pose, session, meditation), it should have a difficulty level assigned (beginner, intermediate, or advanced).
**Validates: Requirements 4.8**

### Offline Functionality Properties

**Property 18: Offline Content Accessibility**
*For any* content that has been downloaded, it should be fully accessible (playable/viewable) when the device has no network connectivity.
**Validates: Requirements 5.5**

**Property 19: Offline Core Functionality**
*For any* core feature (practice sessions, progress tracking, health logging), it should function correctly without network connectivity using locally stored data.
**Validates: Requirements 5.8**

**Property 20: Sync After Reconnection**
*For any* data modifications made while offline, when network connectivity is restored, those changes should be synchronized to the backend within the next sync cycle.
**Validates: Requirements 5.7**

### Recommendation Engine Properties

**Property 21: Time-Constrained Recommendations**
*For any* practice plan request with a specified duration limit, the generated plan's total duration should not exceed the requested time.
**Validates: Requirements 6.7**

**Property 22: Recommendation Respects Contraindications**
*For any* generated practice plan for a profile with contraindications, none of the recommended poses should be in the contraindicated list for that profile.
**Validates: Requirements 6.2**

**Property 23: High Pain Gentle Recommendations**
*For any* profile reporting pain levels >= 7 in any body part, the generated practice plan should contain only gentle or restorative poses, not intense or advanced poses.
**Validates: Requirements 6.3**

### Health Tracking Properties

**Property 24: Health Metrics Persistence**
*For any* health metric logged (sleep, stress, mood, energy, flexibility, balance, weight), the value should be stored with a timestamp and be retrievable in historical queries.
**Validates: Requirements 8.1-8.13**

**Property 25: Pain Reduction Calculation**
*For any* body part with pain logs at two different timestamps, the pain reduction percentage should equal ((initial_pain - current_pain) / initial_pain) * 100.
**Validates: Requirements 7.6**

**Property 26: Calorie Calculation Consistency**
*For any* practice session with known duration, intensity, and user weight, the calories burned calculation should be deterministic and consistent for the same inputs.
**Validates: Requirements 8.14**

**Property 27: Streak Counting Accuracy**
*For any* sequence of practice sessions, the streak count should equal the number of consecutive days with at least one completed session, resetting to 0 after a day with no sessions.
**Validates: Requirements 8.2, 10.1**

### Session Management Properties

**Property 28: Session State Persistence**
*For any* practice session that is paused, resuming should continue from the exact same pose and time position where it was paused.
**Validates: Requirements 11.5**

**Property 29: Session Completion Recording**
*For any* practice session that completes, the system should record the session with all metadata (duration, poses completed, poses skipped, calories burned) and make it available in practice history.
**Validates: Requirements 11.6, 18.1**

### Gamification Properties

**Property 30: Badge Award Conditions**
*For any* achievement milestone (7-day streak, 30-day streak, 100 hours practice, etc.), when the condition is met, the corresponding badge should be awarded exactly once.
**Validates: Requirements 10.1-10.4**

**Property 31: Leaderboard Ranking Correctness**
*For any* set of family profiles with practice data, the leaderboard should rank profiles in descending order by total practice time, with ties broken by current streak length.
**Validates: Requirements 10.5**

### Data Privacy Properties

**Property 32: TLS Encryption for Transmission**
*For any* network communication between app and backend, the connection should use TLS 1.3 or higher encryption.
**Validates: Requirements 14.2**

**Property 33: PIN Protection Enforcement**
*For any* profile with PIN protection enabled, accessing that profile should require correct PIN entry, and incorrect PIN should deny access.
**Validates: Requirements 14.3**

**Property 34: Data Export Completeness**
*For any* profile data export request, the exported data should contain all user data (profile info, health metrics, sessions, pain logs, goals) in the specified format.
**Validates: Requirements 14.4, 26.1**

### Search and Discovery Properties

**Property 35: Search Result Relevance**
*For any* search query, all returned results should match the query in at least one field (pose name, benefits, targeted body parts, or category).
**Validates: Requirements 17.2**

**Property 36: Search Filter Application**
*For any* search with filters (difficulty, duration, category), all returned results should satisfy all applied filter criteria.
**Validates: Requirements 17.4**

### Backup and Restore Properties

**Property 37: Backup-Restore Round Trip**
*For any* profile data, creating a backup and then restoring from that backup should produce data equivalent to the original (all health metrics, sessions, and settings preserved).
**Validates: Requirements 29.4**

**Property 38: Backup Encryption**
*For any* backup created, the backup file should be encrypted before storage, whether stored locally or in cloud.
**Validates: Requirements 29.3**

### Performance Properties

**Property 39: Profile Load Performance**
*For any* profile switch operation, the new profile's data should be loaded and the UI should be ready within 2 seconds.
**Validates: Requirements 2.5**

**Property 40: Recommendation Generation Performance**
*For any* profile update, recalculation of personalized recommendations should complete within 5 seconds.
**Validates: Requirements 1.3**

**Property 41: App Launch Performance**
*For any* app launch on a device with minimum specifications (2GB RAM, Android 8.0+), the main dashboard should be displayed within 3 seconds.
**Validates: Requirements 24.1**

### Content Management Properties

**Property 42: Downloaded Content Deletion Frees Storage**
*For any* downloaded content item, deleting it should increase available device storage by approximately the size of that content item.
**Validates: Requirements 5.6**

**Property 43: Content Version Tracking**
*For any* content item in the library, it should have a version identifier, and updates should increment the version.
**Validates: Requirements 27.3**

### Subscription and Access Control Properties

**Property 44: Premium Feature Access Control**
*For any* premium feature, it should be accessible when a valid premium subscription is active and inaccessible (with appropriate message) when no subscription exists.
**Validates: Requirements 25.2**

**Property 45: Free Tier Feature Availability**
*For any* user without a subscription, core features (basic poses, beginner sessions, progress tracking) should remain fully accessible.
**Validates: Requirements 25.1**

### Guest Profile Properties

**Property 46: Guest Profile Data Non-Persistence**
*For any* guest profile session, after logout, all data created during that session (practice logs, health metrics) should be deleted and not retrievable.
**Validates: Requirements 2.6**

### Notification Properties

**Property 47: Reminder Scheduling Accuracy**
*For any* reminder set for a specific time and days, notifications should be triggered at exactly those times on those days (within 1-minute tolerance).
**Validates: Requirements 16.1, 16.2**

**Property 48: Do Not Disturb Respect**
*For any* scheduled notification, if the device is in Do Not Disturb mode at the notification time, the notification should not be delivered until DND is disabled.
**Validates: Requirements 16.8**

### Favorites Management Properties

**Property 49: Favorites Persistence**
*For any* content item marked as favorite, it should appear in the favorites list and remain there across app restarts until explicitly removed.
**Validates: Requirements 15.1-15.4**

**Property 50: Custom Sequence Creation**
*For any* set of favorite poses arranged in a specific order with durations, saving as a custom sequence should preserve the exact order and durations for future playback.
**Validates: Requirements 15.7, 15.8**



## Error Handling

### Error Categories and Handling Strategies

#### 1. User Input Errors

**Scenarios**:
- Invalid profile data (age out of range, negative weight, etc.)
- Empty required fields
- Invalid pain intensity values
- Malformed search queries

**Handling Strategy**:
- Validate all inputs at the UI layer before submission
- Display clear, localized error messages explaining the issue
- Highlight the specific field with the error
- Provide examples of valid input formats
- Never allow invalid data to reach the database layer

**Example Error Messages**:
```typescript
{
  "age_out_of_range": {
    "en": "Age must be between 15 and 100 years",
    "hi": "आयु 15 से 100 वर्ष के बीच होनी चाहिए"
  },
  "weight_invalid": {
    "en": "Please enter a valid weight between 20 and 300 kg",
    "hi": "कृपया 20 से 300 किलो के बीच वैध वजन दर्ज करें"
  }
}
```

#### 2. Network Errors

**Scenarios**:
- No internet connectivity
- Slow or intermittent connection
- Backend server unavailable
- Request timeout
- Failed content download

**Handling Strategy**:
- Implement exponential backoff for retries (1s, 2s, 4s, 8s, max 30s)
- Queue operations for later sync when offline
- Show clear offline indicators in UI
- Allow core functionality to continue offline
- Cache frequently accessed data
- Provide manual retry option for failed operations

**Error Recovery**:
```typescript
async function fetchWithRetry(url: string, maxRetries: number = 3): Promise<Response> {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      const response = await fetch(url, { timeout: 10000 });
      if (response.ok) return response;
      
      if (response.status >= 500) {
        // Server error, retry with backoff
        await sleep(Math.pow(2, attempt) * 1000);
        continue;
      }
      
      // Client error, don't retry
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    } catch (error) {
      if (attempt === maxRetries - 1) throw error;
      await sleep(Math.pow(2, attempt) * 1000);
    }
  }
  throw new Error('Max retries exceeded');
}
```

#### 3. Storage Errors

**Scenarios**:
- Insufficient device storage
- Database corruption
- File system errors
- Failed encryption/decryption

**Handling Strategy**:
- Check available storage before downloads
- Implement database integrity checks on startup
- Maintain backup of critical data
- Provide storage management UI
- Gracefully degrade when storage is low (disable downloads, suggest cleanup)

**Storage Check**:
```typescript
async function checkStorageBeforeDownload(contentSize: number): Promise<boolean> {
  const availableStorage = await getAvailableStorage();
  const requiredStorage = contentSize * 1.2; // 20% buffer
  
  if (availableStorage < requiredStorage) {
    showError({
      title: "Insufficient Storage",
      message: `Need ${formatBytes(requiredStorage)} but only ${formatBytes(availableStorage)} available`,
      actions: [
        { label: "Manage Storage", action: () => navigateToStorageManagement() },
        { label: "Cancel", action: () => {} }
      ]
    });
    return false;
  }
  return true;
}
```

#### 4. Data Integrity Errors

**Scenarios**:
- Corrupted profile data
- Missing required fields
- Sync conflicts
- Invalid foreign key references

**Handling Strategy**:
- Implement database constraints and triggers
- Validate data integrity on read operations
- Use transactions for multi-step operations
- Implement conflict resolution for sync (last-write-wins with timestamp)
- Log data integrity errors for debugging

**Sync Conflict Resolution**:
```typescript
function resolveSyncConflict(local: any, remote: any): any {
  // Last-write-wins based on timestamp
  if (local.updatedAt > remote.updatedAt) {
    return { resolved: local, action: 'keep_local' };
  } else if (remote.updatedAt > local.updatedAt) {
    return { resolved: remote, action: 'use_remote' };
  } else {
    // Same timestamp, prefer remote (server is source of truth)
    return { resolved: remote, action: 'use_remote' };
  }
}
```

#### 5. Media Playback Errors

**Scenarios**:
- Corrupted video/audio files
- Unsupported media format
- Playback interruption
- Audio focus conflicts

**Handling Strategy**:
- Validate media files after download
- Provide fallback to alternative formats
- Handle interruptions gracefully (phone calls, alarms)
- Resume playback after interruption
- Show clear error messages for corrupted media

**Playback Error Handling**:
```typescript
videoPlayer.on('error', (error) => {
  logError('Video playback error', error);
  
  if (error.code === 'MEDIA_ERR_DECODE') {
    showError({
      title: "Playback Error",
      message: "This video file may be corrupted. Would you like to re-download it?",
      actions: [
        { label: "Re-download", action: () => redownloadContent(videoId) },
        { label: "Skip", action: () => skipToNextPose() }
      ]
    });
  } else {
    showError({
      title: "Playback Error",
      message: "Unable to play this video. Please try again later.",
      actions: [{ label: "OK", action: () => {} }]
    });
  }
});
```

#### 6. Authentication and Authorization Errors

**Scenarios**:
- Invalid PIN
- Expired session
- Unauthorized access attempt
- Profile not found

**Handling Strategy**:
- Implement rate limiting for PIN attempts (max 5 attempts, then lockout)
- Clear error messages without revealing security details
- Automatic session refresh before expiration
- Graceful fallback to login screen

**PIN Validation**:
```typescript
async function validatePIN(profileId: string, pin: string): Promise<boolean> {
  const attempts = await getPINAttempts(profileId);
  
  if (attempts >= 5) {
    const lockoutEnd = await getPINLockoutEnd(profileId);
    if (Date.now() < lockoutEnd) {
      throw new Error('Too many failed attempts. Please try again later.');
    }
    // Reset attempts after lockout period
    await resetPINAttempts(profileId);
  }
  
  const isValid = await checkPIN(profileId, pin);
  
  if (!isValid) {
    await incrementPINAttempts(profileId);
    const remainingAttempts = 5 - (attempts + 1);
    throw new Error(`Incorrect PIN. ${remainingAttempts} attempts remaining.`);
  }
  
  await resetPINAttempts(profileId);
  return true;
}
```

#### 7. AI/ML Model Errors

**Scenarios**:
- Model inference failure
- Invalid input to model
- Model not loaded
- Insufficient device resources for inference

**Handling Strategy**:
- Fallback to rule-based recommendations if ML fails
- Validate inputs before model inference
- Lazy load models only when needed
- Provide graceful degradation

**ML Fallback**:
```typescript
async function generateRecommendations(profile: Profile): Promise<PracticePlan> {
  try {
    // Try ML-based recommendations
    return await mlRecommendationEngine.generate(profile);
  } catch (error) {
    logError('ML recommendation failed, falling back to rule-based', error);
    // Fallback to simple rule-based system
    return ruleBasedRecommendationEngine.generate(profile);
  }
}
```

### Global Error Boundary

Implement a global error boundary to catch unhandled errors:

```typescript
class GlobalErrorBoundary {
  static handleError(error: Error, context: string) {
    // Log error for debugging
    logError(context, error);
    
    // Track in analytics (if user consented)
    if (analyticsConsent) {
      trackError(error, context);
    }
    
    // Show user-friendly error message
    if (error instanceof NetworkError) {
      showOfflineMessage();
    } else if (error instanceof StorageError) {
      showStorageFullMessage();
    } else {
      showGenericErrorMessage();
    }
    
    // Attempt recovery
    attemptErrorRecovery(error, context);
  }
}
```

### Error Logging

All errors should be logged with context for debugging:

```typescript
interface ErrorLog {
  timestamp: Date;
  errorType: string;
  message: string;
  stack?: string;
  context: string;
  profileId?: string; // anonymized
  deviceInfo: {
    os: string;
    osVersion: string;
    appVersion: string;
    deviceModel: string;
  };
}
```


## User Interface Design

### Design Philosophy

The UI design follows these core principles:

1. **Simplicity First**: Clean, uncluttered interfaces that don't overwhelm users
2. **Cultural Sensitivity**: Colors, imagery, and iconography that resonate with Indian culture
3. **Accessibility**: Support for users with varying abilities and tech-savviness
4. **Offline-First Visual Feedback**: Clear indicators of what's available offline
5. **Multi-Generational**: Interfaces that work for teenagers and seniors alike

### Visual Design System

#### Color Palette

**Primary Colors**:
- Lotus Pink: `#E91E63` - Primary brand color, used for CTAs and highlights
- Sage Green: `#4CAF50` - Secondary color for success states and nature elements
- Deep Orange: `#FF5722` - Accent color for warnings and energy

**Neutral Colors**:
- Charcoal: `#424242` - Primary text color
- Light Gray: `#F5F5F5` - Background color
- Medium Gray: `#9E9E9E` - Secondary text and borders
- White: `#FFFFFF` - Card backgrounds and contrast

**Semantic Colors**:
- Success Green: `#2E7D32` - Achievements, completed sessions
- Warning Amber: `#F57C00` - Cautions, moderate pain levels
- Error Red: `#D32F2F` - High pain, errors, contraindications
- Info Blue: `#1976D2` - Tips, information, meditation

#### Typography

**Primary Font**: Noto Sans (supports all Indian languages)
- Regular: 400 weight
- Medium: 500 weight  
- Bold: 700 weight

**Font Scale**:
- H1: 32px (Page titles)
- H2: 24px (Section headers)
- H3: 20px (Card titles)
- Body: 16px (Main content)
- Caption: 14px (Metadata, timestamps)
- Small: 12px (Fine print, disclaimers)

**Language-Specific Adjustments**:
- Hindi/Devanagari: +2px line height for proper character rendering
- Tamil/Telugu: +1px letter spacing for readability
- All regional languages: Minimum 16px font size for accessibility

#### Spacing System

Based on 8px grid system:
- XS: 4px (tight spacing)
- S: 8px (default spacing)
- M: 16px (section spacing)
- L: 24px (component spacing)
- XL: 32px (page margins)
- XXL: 48px (major section breaks)

#### Elevation and Shadows

- Level 0: No shadow (flush elements)
- Level 1: `0 1px 3px rgba(0,0,0,0.12)` (cards)
- Level 2: `0 4px 6px rgba(0,0,0,0.16)` (floating buttons)
- Level 3: `0 8px 12px rgba(0,0,0,0.20)` (modals, dropdowns)

#### Border Radius

- Small: 4px (buttons, inputs)
- Medium: 8px (cards)
- Large: 16px (major containers)
- Circle: 50% (profile pictures, floating buttons)

### Iconography Guidelines

**Icon Style**: Material Design icons with cultural adaptations
**Size Standards**: 16px, 24px, 32px, 48px
**Cultural Icons**:
- Lotus flower for meditation/spirituality
- Om symbol for yoga practices
- Namaste hands for greetings
- Mandala patterns for backgrounds

### User Interface Components

#### Navigation Components

**Bottom Navigation Bar**:
```
[Home] [Practice] [Progress] [Library] [Profile]
  🏠      🧘‍♀️       📊       📚       👤
```

- Fixed at bottom for thumb accessibility
- Icons with text labels in selected language
- Active state with color fill and label
- Badge indicators for notifications

**Top App Bar**:
- Profile switcher (left)
- Page title (center)
- Settings/notifications (right)
- Language selector accessible from any screen

#### Card Components

**Practice Session Card**:
```
┌─────────────────────────────────────┐
│ [Thumbnail]  Morning Flow           │
│              15 min • Beginner      │
│              ⭐⭐⭐⭐⭐ (4.8)        │
│              [Download] [▶ Start]   │
└─────────────────────────────────────┘
```

**Health Metric Card**:
```
┌─────────────────────────────────────┐
│ Pain Level - Lower Back             │
│ ████████░░ 8/10                     │
│ ↓ 2 points from yesterday           │
│ [Log New Reading]                   │
└─────────────────────────────────────┘
```

**Achievement Badge Card**:
```
┌─────────────────────────────────────┐
│        🏆                          │
│    7-Day Streak                     │
│  Earned 2 days ago                  │
│ [Share Achievement]                 │
└─────────────────────────────────────┘
```

#### Button Components

**Primary Button**: Lotus Pink background, white text, medium border radius
**Secondary Button**: White background, Lotus Pink border and text
**Icon Button**: Circular, 48dp touch target, 24dp icon
**Floating Action Button**: Sage Green, bottom-right corner, 56dp diameter

#### Input Components

**Text Input**:
- Material Design outlined style
- Floating labels that translate to selected language
- Error states with red underline and helper text
- Support for right-to-left languages

**Slider Input** (for pain levels, ratings):
- Custom thumb with number display
- Color gradient from green (low) to red (high)
- Haptic feedback on value change
- Large touch targets for accessibility

**Body Part Selector**:
- Interactive human body silhouette
- Tap to select body parts
- Color-coded pain intensity overlay
- Zoom capability for precise selection

#### Modal Components

**Profile Switcher Modal**:
```
┌─────────────────────────────────────┐
│ Select Profile                      │
│                                     │
│ 👤 Priya (You)              [PIN]   │
│ 👨 Papa                     [PIN]   │
│ 👩 Mama                             │
│ 👧 Ananya                           │
│ ➕ Add New Profile                   │
│ 👤 Guest Mode                       │
└─────────────────────────────────────┘
```

**Pain Logging Modal**:
```
┌─────────────────────────────────────┐
│ Log Pain Level                      │
│                                     │
│ Body Part: Lower Back               │
│ Intensity: ████████░░ 8/10          │
│ Frequency: ○ Constant ● Frequent    │
│            ○ Occasional ○ Rare      │
│ Notes: [Optional text field]        │
│                                     │
│ [Cancel]              [Save]        │
└─────────────────────────────────────┘
```

### Screen Specifications

#### Dashboard/Home Screen

**Layout Structure**:
```
┌─────────────────────────────────────┐
│ [Profile] Good Morning, Priya! [⚙️] │
│                                     │
│ ┌─ Today's Practice ──────────────┐ │
│ │ Morning Flow • 15 min           │ │
│ │ [▶ Start Practice]              │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Quick Stats ───────────────────┐ │
│ │ 🔥 7 day streak  📊 2.1h week   │ │
│ │ 😊 Mood: Good    💪 Energy: High│ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Pain Check ────────────────────┐ │
│ │ How are you feeling today?      │ │
│ │ [Body silhouette with hotspots] │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Recent Achievements ───────────┐ │
│ │ 🏆 7-Day Streak  🧘‍♀️ 10 Sessions │ │
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

**Key Features**:
- Personalized greeting with current profile name
- Weather-appropriate practice suggestions
- One-tap access to recommended practice
- Visual pain tracking with body map
- Motivational elements (streaks, achievements)
- Quick health check-in sliders

#### Active Practice Screen

**Layout Structure**:
```
┌─────────────────────────────────────┐
│ [◀] Mountain Pose            [⚙️]   │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │                                 │ │
│ │        [Video Player]           │ │
│ │                                 │ │
│ │ ⏸️  ⏭️  🔊  💬  📱              │ │
│ └─────────────────────────────────┘ │
│                                     │
│ Pose 3 of 12 • 2:30 remaining      │
│ ████████████░░░░░░░░░░░░░░░░░░░░    │
│                                     │
│ 🫁 Breathe in... hold... out...     │
│                                     │
│ ⚠️ Avoid if you have knee pain      │
│                                     │
│ [Skip Pose]           [End Session] │
└─────────────────────────────────────┘
```

**Key Features**:
- Full-screen video with playback controls
- Progress indicator showing session completion
- Real-time breathing guidance
- Safety warnings for current pose
- Easy skip/modify options
- Emergency stop button

#### Progress Hub Screen

**Layout Structure**:
```
┌─────────────────────────────────────┐
│ [◀] Progress                 [📤]   │
│                                     │
│ ┌─ This Week ─────────────────────┐ │
│ │ 🔥 7 days  📊 2.1h  🧘‍♀️ 5 sessions│ │
│ │ [Weekly Chart]                  │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Pain Trends ───────────────────┐ │
│ │ Lower Back: 8→5 (↓37%)          │ │
│ │ [Body heat map comparison]      │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Health Metrics ────────────────┐ │
│ │ Sleep: 7.2h  Stress: Low        │ │
│ │ Mood: 😊     Energy: High       │ │
│ │ [Trend graphs]                  │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Achievements ──────────────────┐ │
│ │ 🏆🏆🏆 3 new badges this month   │ │
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

**Key Features**:
- Visual progress charts and graphs
- Before/after pain comparison heat maps
- Health metric trends over time
- Achievement gallery
- Exportable progress reports
- Goal tracking and milestones

#### Practice Library Screen

**Layout Structure**:
```
┌─────────────────────────────────────┐
│ [◀] Library                  [🔍]   │
│                                     │
│ [Search: "back pain relief"]        │
│                                     │
│ Filters: [All] [Beginner] [15min]   │
│                                     │
│ ┌─ Recommended for You ───────────┐ │
│ │ [Session cards with thumbnails] │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Categories ────────────────────┐ │
│ │ 🧘‍♀️ Morning Flow  🌙 Evening Calm │ │
│ │ 💪 Strength      🤸‍♀️ Flexibility  │ │
│ │ 🧠 Meditation    🫁 Breathing     │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Downloaded ────────────────────┐ │
│ │ ✅ Available offline (1.2 GB)    │ │
│ │ [Downloaded content list]       │ │
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

**Key Features**:
- Smart search with auto-suggestions
- Filter by difficulty, duration, body part
- Personalized recommendations
- Category-based browsing
- Offline content management
- Download progress indicators

#### Profile Settings Screen

**Layout Structure**:
```
┌─────────────────────────────────────┐
│ [◀] Profile Settings         [✏️]   │
│                                     │
│ ┌─ Priya's Profile ───────────────┐ │
│ │ 👤 [Profile Photo]              │ │
│ │ Age: 32  Height: 165cm          │ │
│ │ Weight: 58kg  BMI: 21.3         │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Health Information ────────────┐ │
│ │ Medical Conditions: [2 items]   │ │
│ │ Current Medications: [1 item]   │ │
│ │ Pain Areas: [3 areas]           │ │
│ │ Physical Limitations: None      │ │
│ └─────────────────────────────────┘ │
│                                     │
│ ┌─ Preferences ───────────────────┐ │
│ │ Language: हिंदी                  │ │
│ │ Voice: Female (Priya)           │ │
│ │ Practice Time: 6:00 AM          │ │
│ │ Reminders: Enabled              │ │
│ └─────────────────────────────────┘ │
│                                     │
│ [Export Data] [Delete Profile]      │
└─────────────────────────────────────┘
```

**Key Features**:
- Comprehensive health profile editing
- Language and voice preferences
- Reminder and notification settings
- Data export and privacy controls
- Profile deletion with confirmation

### User Flow Diagrams

#### First-Time User Onboarding Flow

```
Start App
    ↓
Welcome Screen (Language Selection)
    ↓
Create First Profile
    ↓
Basic Info (Name, Age, Gender)
    ↓
Physical Measurements (Height, Weight)
    ↓
Health Conditions (Medical History)
    ↓
Pain Assessment (Body Map)
    ↓
Fitness Level & Goals
    ↓
Practice Preferences (Time, Duration)
    ↓
Voice & Language Settings
    ↓
Safety Disclaimer & Consent
    ↓
Download Essential Content
    ↓
First Practice Recommendation
    ↓
Dashboard (Onboarding Complete)
```

#### Daily Practice Session Flow

```
Dashboard
    ↓
Tap "Start Practice"
    ↓
Pre-Practice Health Check
    ↓
Practice Plan Preview
    ↓
Download Check (if needed)
    ↓
Practice Session Begins
    ↓
Video Playback with Guidance
    ↓
Pose-by-Pose Progression
    ↓
Optional Pose Modifications
    ↓
Session Completion
    ↓
Post-Practice Health Check
    ↓
Session Summary & Rating
    ↓
Achievement Notifications
    ↓
Return to Dashboard
```

#### Pain Tracking and Analysis Flow

```
Dashboard Pain Check
    ↓
Tap Body Part on Silhouette
    ↓
Pain Intensity Slider (0-10)
    ↓
Pain Frequency Selection
    ↓
Optional Notes Entry
    ↓
Save Pain Log
    ↓
AI Analysis of Pain Patterns
    ↓
Updated Practice Recommendations
    ↓
Progress Tracking Update
    ↓
Return to Dashboard
```

#### Multi-Profile Switching Flow

```
Any Screen
    ↓
Tap Profile Icon
    ↓
Profile Selection Modal
    ↓
Select Different Profile
    ↓
PIN Entry (if protected)
    ↓
Profile Data Loading
    ↓
UI Update to New Profile
    ↓
Dashboard for Selected Profile
```

### Interactive Elements

#### Animations and Transitions

**Page Transitions**:
- Slide transitions between main screens (300ms ease-out)
- Fade transitions for modal overlays (200ms ease-in-out)
- Scale animations for button presses (100ms ease-out)

**Loading States**:
- Skeleton screens for content loading
- Progress bars for downloads
- Shimmer effects for image loading
- Breathing animation during meditation

**Micro-interactions**:
- Haptic feedback on button taps
- Ripple effects on card touches
- Bounce animation for achievement unlocks
- Pulse animation for active practice timer

#### Feedback Mechanisms

**Visual Feedback**:
- Color changes for button states
- Progress indicators for all operations
- Success/error toast messages
- Badge notifications for achievements

**Haptic Feedback**:
- Light tap for button presses
- Medium tap for important actions
- Heavy tap for warnings/errors
- Custom patterns for achievements

**Audio Feedback**:
- Gentle chime for session completion
- Bell sound for meditation intervals
- Voice confirmation for important actions
- Optional sound effects for gamification

### Accessibility Design

#### Visual Accessibility

**High Contrast Mode**:
- Alternative color palette with higher contrast ratios
- Bold text options for better readability
- Larger touch targets (minimum 44dp)
- Clear visual hierarchy with proper spacing

**Font Scaling Support**:
- Dynamic type support up to 200% scaling
- Responsive layouts that adapt to larger text
- Icon scaling with text size
- Maintained readability at all sizes

**Color Blindness Support**:
- Never rely solely on color to convey information
- Use patterns, shapes, and text labels
- Test with color blindness simulators
- Provide alternative visual indicators

#### Motor Accessibility

**Touch Targets**:
- Minimum 44dp touch targets for all interactive elements
- Adequate spacing between touch targets (8dp minimum)
- Support for external keyboards and switches
- Voice control integration where possible

**Gesture Alternatives**:
- Button alternatives for all swipe gestures
- Long press alternatives for complex gestures
- Single-tap alternatives for multi-tap actions
- Customizable gesture sensitivity

#### Cognitive Accessibility

**Simplified Mode for Seniors**:
- Larger text and buttons by default
- Reduced visual complexity
- Step-by-step guidance with clear instructions
- Consistent navigation patterns
- Confirmation dialogs for important actions

**Clear Information Architecture**:
- Logical grouping of related features
- Consistent terminology throughout the app
- Clear labels and descriptions
- Progressive disclosure of complex features

#### Screen Reader Support

**VoiceOver/TalkBack Compatibility**:
- Semantic markup for all UI elements
- Descriptive labels for images and icons
- Proper heading hierarchy
- Focus management for modal dialogs
- Custom accessibility hints for complex interactions

**Content Descriptions**:
- Alt text for all images and videos
- Descriptive labels for interactive elements
- Context information for form fields
- Progress announcements for long operations

### Responsive Design

#### Breakpoints

**Phone Sizes**:
- Small: 320-375px width (older Android phones)
- Medium: 375-414px width (standard smartphones)
- Large: 414px+ width (large smartphones)

**Tablet Sizes**:
- Small Tablet: 768-1024px width (iPad Mini, small Android tablets)
- Large Tablet: 1024px+ width (iPad Pro, large Android tablets)

#### Layout Adaptations

**Phone Layout**:
- Single column layout
- Bottom navigation bar
- Collapsible sections
- Swipe gestures for navigation

**Tablet Layout**:
- Two-column layout where appropriate
- Side navigation panel
- Larger video player
- Split-screen for practice and instructions

#### Content Scaling

**Text Scaling**:
- Responsive font sizes based on screen size
- Optimal line lengths for readability
- Proper spacing ratios maintained

**Image Scaling**:
- Multiple image resolutions for different densities
- Responsive images that scale with container
- Lazy loading for performance

**Video Scaling**:
- Adaptive bitrate streaming
- Multiple resolution options
- Full-screen mode for all devices

### Security and Privacy Design

#### Data Encryption Indicators

**Visual Indicators**:
- Lock icons for encrypted data
- Security badges for sensitive information
- Clear privacy status indicators
- Encryption status in settings

#### Consent Management

**Privacy Controls**:
- Granular consent options
- Easy opt-out mechanisms
- Clear data usage explanations
- Regular consent renewal prompts

**Data Transparency**:
- Clear data collection notices
- Easy access to privacy policy
- Data usage dashboard
- Export and deletion options

#### PIN Protection UI

**PIN Entry**:
- Secure PIN entry with masked digits
- Biometric authentication options
- Account lockout after failed attempts
- Clear security status indicators

**Profile Protection**:
- Visual indicators for protected profiles
- Easy PIN setup and changes
- Security questions for PIN recovery
- Clear security recommendations

This completes the comprehensive design document for the personalized yoga and meditation mobile application. The design prioritizes user safety, accessibility, cultural sensitivity, and offline functionality while providing a rich, engaging experience for users across different age groups and technical abilities.