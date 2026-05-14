# PRD.md

# QuestionPro UX - IDI Studies

---

# 1. Overview

## Product Name
QuestionPro UX - IDI Studies

## Feature Summary
Introduce In-Depth Interview (IDI) studies into QuestionPro UX with two moderation modes:

- Human Moderated
- AI Moderated

The feature will enable researchers to conduct qualitative interviews, generate insights from conversations, manage participant intelligence, and provide stakeholder-friendly research consumption experiences.

This is not intended to be a standalone video interviewing tool. The long-term direction is to create a unified qualitative research intelligence platform tightly integrated with QuestionPro UX and InsightsHub.

---

# 2. Problem Statement

Current UX research workflows are fragmented across:
- Interview scheduling tools
- Video conferencing tools
- Note-taking tools
- Analysis tools
- Insight repositories

Researchers spend significant time:
- coordinating interviews
- extracting insights manually
- synthesizing findings
- sharing findings with stakeholders

Stakeholders often:
- do not watch interview recordings
- do not read transcripts
- struggle to consume qualitative insights efficiently

Additionally, organizations lose valuable qualitative intelligence after studies conclude because insights are not structured, searchable, or connected across studies.

---

# 3. Goals

## Primary Goals
- Enable researchers to run moderated IDI studies inside QuestionPro UX
- Introduce AI Moderated interview capability
- Create structured insight extraction workflows
- Improve stakeholder accessibility to qualitative insights
- Build persistent participant intelligence

## Secondary Goals
- Increase stickiness of QuestionPro UX
- Expand qualitative research capabilities
- Differentiate from commodity IDI tools
- Create foundation for future AI research workflows

---

# 4. Non-Goals (V1)

The following are explicitly out of scope for V1:
- AI-generated emotional truth detection
- Fully autonomous research agents
- Complex longitudinal behavioral prediction
- Multi-language live translation
- AI avatar moderators
- Advanced journey orchestration
- Deep quantitative correlation engines
- Automated decision-making recommendations

---

## Information Architecture Rules

Core entities are:
- Study
- Participant
- Session
- Insight
- Theme
- Clip
- Transcript

Relationships between entities should remain visible throughout the UX.

Avoid isolated screens that lose study context.

---

# 5. User Types

## Primary Users
- UX Researchers
- Product Researchers
- Research Operations Teams

## Secondary Users
- Product Managers
- Designers
- Executives
- Customer Experience Teams
- Stakeholders / Observers

---

# 6. Core Concepts

## 6.1 Study Type

### IDI Study

A qualitative research study involving conversational interviews with participants.

---

## 6.2 Moderation Mode

### Human Moderated
A researcher conducts the interview live.

### AI Moderated
An AI interviewer conducts the session based on a structured discussion guide.

Potential future:
- Hybrid Moderation

---

# 7. Core Functional Areas

# 7.1 Study Creation

## Requirements

Researchers must be able to:
- Create an IDI study
- Select moderation mode
- Define research objectives
- Configure discussion guides
- Configure participant requirements
- Launch studies

---

## Study Creation Flow

### Step 1: Study Type
- Select IDI Study

### Step 2: Moderation Mode
Options:
- Human Moderated
- AI Moderated

### Step 3: Research Goals
Fields:
- Study title
- Research objective
- Target audience
- Key research questions
- Hypotheses
- Success criteria

### Step 4: Discussion Guide

#### Human Moderated
Capabilities:
- Manual guide creation
- AI-assisted guide generation
- Section organization
- Questions
- Probes
- Time estimates

#### AI Moderated
Capabilities:
- Structured guide required
- AI-generated draft guide
- Conversation style selection
- Probe depth selection
- AI autonomy configuration

AI Settings:
- Style:
  - Professional
  - Friendly
  - Neutral

- Probe Depth:
  - Light
  - Balanced
  - Deep

- Autonomy:
  - Strict
  - Guided
  - Exploratory

### Step 5: Participant Criteria
Capabilities:
- Demographic targeting
- Screening questions
- Prior participation filtering
- Reliability filtering
- Domain expertise filtering
- Communication richness indicators

### Step 6: Review & Launch
Capabilities:
- Study summary
- Configuration validation
- Missing setup warnings
- Launch CTA

---

# 7.2 Human Moderated Sessions

## Requirements

Researchers must be able to:
- Schedule interviews
- Invite participants
- Conduct live sessions
- Record interviews
- Add notes and tags
- Bookmark moments
- Allow observers

---

## Features

### Scheduling
- Calendar integration
- Time zone support
- Participant reminders

### Live Session Room
Capabilities:
- Video call
- Screen sharing
- Observer mode
- Notes panel
- Timestamped tagging
- Clip bookmarking

### AI Copilot
Capabilities:
- Topic coverage tracking
- Follow-up suggestions
- Contradiction detection
- Missed topic suggestions
- Live summary generation

Important:
AI should assist quietly and not interrupt moderator workflow.

---

# 7.3 AI Moderated Sessions

## Requirements

Participants must be able to:
- Join asynchronous AI interviews
- Interact conversationally
- Answer guided research questions
- Complete tasks and follow-ups

---

## AI Moderator Behavior

### Supported Modes
- Conversational interviews
- Task-based interviews
- Prototype walkthroughs

### AI Behaviors
- Ask follow-up questions
- Clarify vague answers
- Adapt probe depth
- Stay aligned to discussion guide

### Constraints
- Respect autonomy configuration
- Avoid hallucinated context
- Avoid excessive conversational filler

---

# 7.4 Participant Intelligence Layer

## Objective

Build persistent participant intelligence across studies.

---

## Participant Profile

### Static Data
- Demographics
- Geography
- Occupation
- Industry
- Device usage

### Behavioral Signals
- Response richness
- Talkativeness
- Reliability
- Session completion rate
- Technical fluency
- Research familiarity

### Research History
- Prior studies
- Themes associated
- Historical participation
- Past feedback patterns

---

## Usage Areas

Participant Intelligence should appear:
- During recruitment
- During participant selection
- During session review
- In participant detail views

---

# 7.5 Insight Layer

## Objective

Transform interview data into structured research intelligence.

---

## AI Processing

Process:
- Transcripts
- Notes
- Tags
- Clips
- Tasks
- Reactions

---

## Insight Objects

Each insight should contain:
- Title
- Description
- Supporting evidence
- Associated clips
- Associated quotes
- Confidence score
- Frequency
- Severity
- Impacted personas

---

## Theme Detection
Capabilities:
- Automatic theme extraction
- Cross-interview clustering
- Emerging trend detection
- Contradiction identification

---

# 7.6 Stakeholder Experience Layer

## Objective

Enable stakeholders to consume qualitative insights quickly without reviewing entire interviews.

---

## Features

### Executive Summary
Contains:
- Top findings
- Key risks
- Opportunities
- High-level insights

### Theme Explorer
Allows:
- Theme navigation
- Clip exploration
- Quote exploration
- Participant filtering

### Insight Reels
Auto-generated clips grouped by:
- Frustration
- Delight
- Confusion
- Requests
- Objections

### Live Observation Room
Stakeholders can:
- Watch live sessions
- Add notes
- Bookmark moments
- Suggest follow-up questions

---

# 8. Information Architecture

Core entities:

- Study
- Moderation Mode
- Participant
- Session
- Discussion Guide
- Insight
- Theme
- Clip
- Evidence
- Transcript
- Stakeholder Note

---

# 9. UX Principles

## Principles

- Keep setup simple
- Progressive disclosure
- Shared workflow between moderation modes
- AI should feel assistive, not magical
- Evidence-backed insights only
- Reduce stakeholder cognitive load
- Minimize transcript dependency

---

# 10. Success Metrics

## Adoption Metrics
- Number of IDI studies created
- Human vs AI moderation usage
- Study completion rate

## Engagement Metrics
- Average session duration
- Stakeholder session views
- Insight reel views
- Theme explorer usage

## AI Metrics
- AI follow-up acceptance rate
- AI insight usefulness ratings
- AI-generated guide adoption rate

## Business Metrics
- Qualitative research feature adoption
- Expansion revenue influence
- Retention improvement

---

# 11. Future Considerations

Potential future enhancements:
- Hybrid moderation
- AI-generated highlight narratives
- Longitudinal participant intelligence
- Cross-study organizational memory
- Conversational insight querying
- Adaptive interview branching
- Automated research synthesis
- Research recommendation engine