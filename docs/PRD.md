# Product Requirements Document (PRD)

## 1. Project Overview

**Name:** YKI Swedish Vocab
**Goal:** An iOS-only vocabulary app for adult immigrants in Finland preparing for the Swedish YKI B1/B2 exam through focused, practical vocabulary learning.
**Vibe:** Minimalist, clean, exam-focused

## 2. Core Features (MVP)

* Flashcard Vocabulary Learning: High-frequency, YKI-relevant words and phrases with meaning and short usage context – Enables efficient exam-oriented memorization
* Difficulty Marking: Users mark words as easy or hard – Allows personalized reinforcement
* Spaced Repetition Engine: Automatically resurfaces hard and due words – Improves long-term retention
* Offline Access: All downloaded vocabulary available offline – Supports learning without connectivity
* Tiered Content Access: Free users access ~100 curated essentials; paid unlocks full set – Encourages trial and conversion

## 3. Tech Stack (Constraints)

* Frontend: Native iOS (SwiftUI)
* Backend: Local-first with lightweight cloud sync for auth and purchases
* State Management: Local persistence with simple observable state
* Deployment: Apple App Store only

## 4. User Flow (Step-by-Step)

1. User opens app → sees simple onboarding explaining YKI-focused vocabulary learning.
2. User signs in with Apple → account created silently.
3. User lands on vocabulary list → starts flashcard session immediately.
4. User reviews card → marks as easy or hard.
5. App schedules next review via spaced repetition → progress updates locally.
6. Free user hits content limit → upgrade prompt shown.

## 5. Data Model (Schema)

* Users: id, apple_id, created_at, subscription_tier
* VocabularyItems: id, word, translation, context, scenario
* UserProgress: id, user_id, vocabulary_id, difficulty, next_review_at

## 6. Non-Functional Requirements & Rules

* Performance: All core learning flows must work offline with instant response.
* Simplicity: No grammar lessons, no gamification, no non-essential UI elements.
* Monetization Rules: Only Free and Plus tiers in MVP; Premium and AI features excluded.
* AI Usage: No AI features exposed in MVP; credit system deferred to later versions.
