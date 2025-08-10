## Overview

This changelog outlines five bugs that were found and fixed in the  
Lead Management & Scheduling App.

---

### 1. Missing Lead Industry in Records

**File**: `src/types/Lead.ts`  
**Severity**: Critical  
**Status**: Fixed

#### What Happened

The industry a lead selected in the form was not saved.

#### Cause of the Issue

The `Lead` interface was missing the `industry` field after recent form changes.

#### Solution Implemented

Added the missing field and ensured it was mapped correctly during submission.

#### Result

- ✅ Complete lead profiles
- ✅ Improved segmentation and analytics
- ✅ No silent data drops

---

### 2. AI Selecting Wrong Output Index

**File**: `src/services/aiHandler.ts`  
**Severity**: Critical  
**Status**: Fixed

#### What Happened

Users often got fallback messages instead of personalized AI responses.

#### Cause of the Issue

The system was pulling `choices[1]` instead of `choices[0]` from the API response.

#### Solution Implemented

Updated to reference `[0]` to fetch the correct output.

#### Result

- ✅ More accurate responses
- ✅ Fewer fallback messages
- ✅ Better user experience

---

### 3. Duplicate Email Sends

**File**: `src/services/emailService.ts`  
**Severity**: Critical  
**Status**: Fixed

#### What Happened

Each lead submission sent two identical confirmation emails.

#### Cause of the Issue

The send function was triggered twice without any duplication check.

#### Solution Implemented

Removed the extra trigger and added a one-time send safeguard.

#### Result

- ✅ Single email per submission
- ✅ Reduced server strain
- ✅ Lower spam detection chance

---

### 4. Data Loss on Refresh

**File**: `src/services/databaseService.ts`  
**Severity**: Major  
**Status**: Fixed

#### What Happened

Leads disappeared whenever the user refreshed the page.

#### Cause of the Issue

Leads were only stored locally without being saved to the database.

#### Solution Implemented

Inserted a Supabase write operation after each successful submission.

#### Result

- ✅ Persistent lead storage
- ✅ Synced local and remote records
- ✅ Eliminated accidental data loss

---

### 5. React Router Warnings

**File**: `src/routes/routerConfig.ts`  
**Severity**: Minor  
**Status**: Fixed

#### What Happened

React Router v7 deprecation warnings appeared during navigation.

#### Cause of the Issue

`startTransition` and `relativeSplatPath` flags were missing in the router config.

#### Solution Implemented

Added both flags per migration guidelines.

#### Result

- ✅ No more console warnings
- ✅ Cleaner developer logs
- ✅ Future-proof navigation setup
