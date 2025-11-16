# Relationship Manager

> **AI-powered relationship management system built with the BMAD Method framework**

A guided approach to nurturing meaningful connections through intelligent note-taking, automated insights, and thoughtful outreach reminders—all powered by Airtable integration and AI agents.

## 🎯 Vision

**Purposeful connection, intentionally maintained**

Relationships fade not because of lack of care, but often because of the friction of remembering and following through. This system provides a reliable, structured approach to preserve the small, meaningful details that make friendships thrive.

## ✨ Core Features

### 🤖 AI-Powered Intelligence
- **Intelligent Note Input**: Single text box captures observations; AI categorizes and updates profiles automatically
- **Smart Message Drafting**: Personalized outreach templates tailored to context and relationship tone
- **Action Suggestions**: AI recommends when and how to reconnect thoughtfully
- **Life-Change Detection**: Automatically surfaces important updates in relationships

### 📊 Relationship Tracking
- **Personal Profile Pages**: Complete profiles with basics, interests, life events, shared history
- **Connection Reminders**: Birthdays, milestones, follow-ups with timely prompts
- **Cadence Management**: Configurable outreach intervals (e.g., reconnect every 30/45/60 days)
- **Relationship Health Metrics**: Dashboard showing contact frequency, touchpoint consistency

### 🔄 Airtable Integration
- **Seamless Sync**: Your Airtable database remains the source of truth
- **Automated Updates**: AI-parsed notes update structured fields
- **API Access**: Full REST API for custom integrations

## 📋 Database Schema

### Core Fields

#### Identity
- **Name**: Primary identifier
- **Summary**: One-sentence relationship overview
- **Category & Gender**: Demographics and grouping
- **Picture**: Profile image

#### Relationship Context
- **Note**: Multiline notes for meetings and impressions
- **Group**: Single-select (Family, Friend, Network, Colleagues, Growing)
- **Status**: Next step indicator
- **Include/Archive**: Core circle marking
- **Tags**: Theme or interest segmentation

#### Cadence & Scheduling
- **Last Contact**: Date of last interaction
- **Cadence**: Desired outreach interval (days)
- **Next Due**: Formula-generated reminder date
- **Is Due / is_due**: Overdue flags

#### Professional Context
- **Company**: Current employer
- **Job**: Position/title
- **Met Date**: When you first connected

#### Engagement History
- **Touches**: Linked records of individual interactions
- **Description**: Extended bio
- **Markdown**: Formatted content for rendering

## 🚀 Development Framework

This project follows the **BMAD Method** (Breakthrough Method for Agile AI-Driven Development):

- **Phase 1**: Analysis & Requirements
- **Phase 2**: Planning (PRD, Architecture, UX)
- **Phase 3**: Solutioning (Technical Design)
- **Phase 4**: Implementation (Story-centric development)

### BMAD Integration
```bash
# Install BMAD Method framework
npx bmad-method@alpha install

# Initialize project workflow
*workflow-init
```

## 🛠️ Tech Stack

- **Backend**: Airtable (Database)
- **AI Agent**: Claude/GPT for note processing and insights
- **Frontend**: TBD (planned)
- **Integration**: Airtable API v0
- **Development**: BMAD Method framework

## 📖 Airtable Configuration

### API Details
```
Base ID: appaxtoj0JmpSN2hE
Table ID: tblYBIz2V2XlO3Mf9
Base URL: https://api.airtable.com/v0
```

### Rate Limits
- 5 requests/second per base
- Use proper authentication headers

## 🎨 User Workflow

1. **Capture**: Enter notes after interactions
2. **Process**: AI interprets & categorizes  
3. **Review**: Verify updates in weekly sessions
4. **Engage**: Send AI-crafted messages
5. **Reflect**: Monitor relationship health metrics

## 📊 Key Metrics

- **Contact Frequency**: How often you reach out
- **Touchpoint Consistency**: Follow-up regularity  
- **Engagement Quality**: Meaningfulness of interactions
- **Database Freshness**: Up-to-date profile percentage

## 🎯 Design Principles

- **Simplicity & Clarity**: Minimize friction in data entry
- **Enjoyable Interactions**: Satisfying UX with small rewards
- **Human-Centered**: Metrics support care, not just data collection
- **Mobile-Friendly**: Quick on-the-go note capture

## 🔮 Future Enhancements

- [ ] Sentiment tracking for interactions
- [ ] Multi-dimensional scoring (closeness, energy, importance)
- [ ] Communication channel preferences
- [ ] Automated anniversary reminders
- [ ] Relationship timeline visualization
- [ ] Heatmaps for touch frequency
- [ ] "Top 20 People" executive dashboard

## 📚 Documentation

- Vision Document (see docs/)
- Database Schema (see docs/)
- API Reference (see docs/)
- **BMAD Method Plans**
  - Phase 1 – Analysis & Requirements (`docs/bmad/phase-1-analysis.md`)
  - Phase 2 – Planning / PRD (`docs/bmad/phase-2-planning.md`)
  - Phase 3 – Solutioning / Technical Design (`docs/bmad/phase-3-solutioning.md`)

## 🤝 Contributing

Contributions welcome! This project uses:
- BMAD Method for development workflow
- Git flow for branching
- Conventional commits for changelog

## 📄 License

MIT License - See LICENSE file for details

## 🙏 Acknowledgments

- Built with [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD)
- Powered by Airtable
- AI capabilities by Claude/GPT

---

**Status**: 🚧 Planning Phase - Following BMAD Method Track

*Turning small moments into stronger, long-lasting relationships.*
