
## Overview

This document declares the use of Artificial Intelligence (AI) tools throughout the development of The Hive project. 
---
### 1. **Cursor AI Editor**
- **Purpose:** AI-assisted development, code completion, refactoring and problem-solving
- **Usage Context:**
  - Code completion and suggestions for boilerplate code
  - Suggesting common patterns for Spring Boot controllers and services
  - TypeScript/Vue.js component structure recommendations
  - SQL query syntax suggestions
  - Test method scaffolding
  - Understanding complex Spring Security configurations
  - Debugging Docker compose networking issues
  - Understanding Geohash algorithms for location-based features
  - Code refactoring and optimization
  - Batch renaming and structural changes
  - Code explanation and documentation generation

---

### 2. **Figma AI Features**
- **Purpose:** UI/UX design assistance and design exploration
- **Usage Context:**
  - Exploring layout possibilities and design patterns
  - Generating design variations for components
  - Color palette suggestions
  - Spacing and typography recommendations
  - Design system consistency

---

## Challenges Encountered with AI Usage

### 1. **Conflicting Configurations Due to Rushing**
**Problem:** When working quickly, the LLM generated both `WebConfig` and `SecurityConfig`, each containing different CORS settings. This created conflicting configurations that were difficult to identify.

**Impact:** 
- Deployment environment behaved differently from local development
- Took significant time to understand the root cause
- CORS errors were inconsistent and hard to debug

---

### 2. **Debugging Complexity with Nested Functions**
**Problem:** Heavy reliance on AI-generated code made debugging challenging. Some failing tests produced error messages coming from nested functions, making root cause analysis much harder.

**Impact:**
- Difficult to trace where errors originated
- Spent extra time understanding the call stack
- Error messages were not always clear or helpful

---

### 3. **Out-of-Scope Test Generation**
**Problem:** When generating tests, AI sometimes created unnecessary tests that were out of scope for the actual requirements.

**Impact:**
- Had to delete or significantly modify many generated tests
- Wasted time reviewing irrelevant test cases
- Some tests tested implementation details rather than behavior

I manually reviewed generated tests and removed those that didn't align with my testing needs.

