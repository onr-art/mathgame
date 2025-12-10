# Codebase Analysis: Space Quest Math Learning Platform

## Overview

This codebase contains a dual-platform math learning application called "Space Quest" with both web and mobile implementations. The project combines traditional math drill exercises with AI-generated content and includes components for interactive experience generation from visual inputs.

### Project Structure Updates
- All markdown documentation has been moved to the `doc/` folder.
- SVG graphics are stored in the `assets/` directory.
- Log files are now centralized in the `logs/` directory.
- The `.agent` directory is no longer ignored by Git, allowing rule modifications.
- `rules.md` now includes compact APK build commands, pure JavaScript guidelines, and file organization standards.
- Updated build scripts use Docker for both debug and release APK generation.


## Architecture

### Project Structure
- **Web Application** (`/`): React + TypeScript + Vite, focused on math learning games
- **Mobile Application** (`mobile_app/`): React Native + Expo, identical math game functionality
- **Shared Services** (`services/`): AI-powered math problem generation
- **Components** (`components/`): Web UI components for interactive experiences (cleaned)
- **Mobile Components** (`mobile_app/components/`): Mobile-optimized React Native components

### Technology Stack
- **Frontend**: React 18, TypeScript, Tailwind CSS
- **Mobile**: React Native, Expo Router, NativeWind
- **AI Integration**: OpenAI-compatible API (configured for custom GLM-4.6 model)
- **Build Tools**: Vite (web), Expo CLI (mobile)

## Key Components

### Web Components

#### [`components/Hero.tsx`](components/Hero.tsx:10)
- **Purpose**: Animated hero section with wireframe-to-interactive transformation effects
- **Key Logic**: `DrawingTransformation` component cycles through wireframe → drawing → alive states
- **Features**: Fixed background animations, patent/game/data transformation themes



### Mobile Components

#### [`mobile_app/components/StarBackground.tsx`](mobile_app/components/StarBackground.tsx:25)
- **Purpose**: Animated starfield background for mobile app
- **Key Logic**: Pattern-based star generation with animated opacity shifts
- **Features**: Hardware-accelerated animations using React Native Reanimated

## Services and API Integrations

### AI Math Problem Generation

#### [`services/AiApi.ts`](services/AiApi.ts:49)
- **Purpose**: AI-powered math problem generation with fallback system
- **Key Functions**:
  - `checkSystemStatus()`: Validates AI API connectivity
  - `generateMathAdventure()`: Creates story-based math problems
  - `generateMultiplicationTricks()`: Teaches mental math techniques
  - `generateCardBattleLevels()`: Card game themed multiplication practice
- **Features**: Multi-language support (EN/TR), structured JSON responses, graceful degradation

#### [`mobile_app/services/AiApi.ts`](mobile_app/services/AiApi.ts:31)
- **Purpose**: Mobile-optimized version of AI services
- **Key Differences**: Simplified fallbacks, React Native compatibility

### Configuration

#### [`config.tsx`](config.tsx:12)
- **Purpose**: Centralized configuration for AI provider settings
- **Current Setup**: Custom GLM-4.6 model via Z.AI API
- **Features**: Environment-agnostic configuration without .env files

## Main Application Logic

### Web Math Game

#### [`App.tsx`](App.tsx:291)
- **Purpose**: Main math learning game interface
- **Key Logic**:
  - State management for game flow (MENU → LOADING → PLAYING → VICTORY)
  - Local math problem generation with `generateLocalProblem()`
  - AI integration for advanced topics (Adventure, Tricks, Cards)
  - Scoring system with streaks and audio feedback
- **Features**: Bilingual support, QR code generation for mobile access, API status monitoring

#### [`index.tsx`](index.tsx:14)
- **Purpose**: Application entry point
- **Key Logic**: Standard React 18 root rendering

### Mobile Math Game

#### [`mobile_app/app/_layout.tsx`](mobile_app/app/_layout.tsx:99)
- **Purpose**: Root layout with error boundary and global error handling
- **Key Logic**: `ErrorBoundary` class component with error logging
- **Features**: Global error capture, safe area handling, dark theme

#### [`mobile_app/app/index.tsx`](mobile_app/app/index.tsx:280)
- **Purpose**: Mobile game implementation with identical logic to web version
- **Key Logic**:
  - `generateLocalProblem()`: Client-side math generation
  - Game state management with React hooks
  - Touch-optimized UI with `Pressable` components
- **Features**: Native audio synthesis, local IP detection for Expo Go, card battle UI variants

## Development Suggestions

### Immediate Improvements


2. **Error Handling Enhancement**: Add more robust error boundaries and user feedback for AI API failures.

3. **Performance Optimization**:
   - Implement problem caching to reduce API calls
   - Add lazy loading for component imports
   - Optimize PDF rendering for large documents

### Feature Enhancements
1. **User Progress Tracking**: Add persistent storage for user scores, completed levels, and learning analytics.

2. **Adaptive Difficulty**: Implement dynamic difficulty adjustment based on user performance.

3. **Offline Mode**: Enhance local problem generation to cover all topics comprehensively.

4. **Social Features**: Add leaderboards, achievements, and sharing capabilities.

### Technical Improvements
1. **Testing Suite**: Add unit tests for math generation logic and component behavior.

2. **Type Safety**: Expand TypeScript interfaces for better type coverage, especially for AI responses.

3. **Accessibility**: Implement ARIA labels, keyboard navigation, and screen reader support.

4. **Internationalization**: Expand language support beyond EN/TR, add RTL language support.

### Architecture Considerations
1. **State Management**: Consider implementing Zustand or Redux for complex state scenarios.

2. **API Abstraction**: Create a more flexible API layer to easily switch between different AI providers.

3. **Component Library**: Extract common UI patterns into a shared design system.

4. **CI/CD Pipeline**: Set up automated testing and deployment for both web and mobile platforms.

### Mobile-Specific Enhancements
1. **Native Features**: Integrate device vibration, local notifications, and offline storage.

2. **Performance**: Optimize animations and reduce bundle size for better mobile performance.

3. **App Store Preparation**: Add app icons, splash screens, and store metadata.