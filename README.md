# Professional Profile Skill for Claude Code

This skill makes your resume and career goals available to Claude Code so it can provide context-aware coding assistance aligned with your experience and job search objectives.

## Installation

### Option 1: User Skills Directory (Recommended)
Place this skill in your Claude Code user skills directory:

```bash
# On macOS/Linux
mkdir -p ~/.claude/skills/professional-profile
cp SKILL.md resume.md career-goals.md ~/.claude/skills/professional-profile/

# On Windows
mkdir %USERPROFILE%\.claude\skills\professional-profile
copy SKILL.md %USERPROFILE%\.claude\skills\professional-profile\
copy resume.md %USERPROFILE%\.claude\skills\professional-profile\
copy career-goals.md %USERPROFILE%\.claude\skills\professional-profile\
```

### Option 2: Project-Specific Skills
Alternatively, place it in your project's skills directory:

```bash
mkdir -p .claude/skills/professional-profile
cp SKILL.md resume.md career-goals.md .claude/skills/professional-profile/
```

## Files Included

1. **SKILL.md** - Instructions for Claude Code on when and how to use your profile
2. **resume.md** - Your complete resume in markdown format
3. **career-goals.md** - Your career objectives (template - customize this!)
4. **README.md** - This file

## Setup Steps

1. **Create the skill directory**:
   - Choose either Option 1 or Option 2 above
   - Create the directory structure

2. **Copy the files**:
   - Move all three files (SKILL.md, resume.md, career-goals.md) to the directory

3. **Customize career-goals.md**:
   - Open `career-goals.md` in your editor
   - Fill in your specific career objectives, target companies, and goals
   - This is a template - make it your own!

4. **Verify installation**:
   - Start Claude Code
   - In a new project, ask: "What skills do you have access to?"
   - Claude should list "professional-profile" among available skills

## How It Works

Once installed, Claude Code will automatically reference your professional profile when:
- You start new projects or create code examples
- You ask for code review or refactoring suggestions
- You're working with technologies in your tech stack (React, TypeScript, etc.)
- You ask for career or portfolio project recommendations
- You're implementing accessibility or performance features

## Example Usage

### Starting a new project
```
You: "I want to build a component library for my portfolio"

Claude Code: Based on your experience building 25+ reusable UI components at 
PartySlate, let's create a modern setup using Vite, TypeScript, React, and 
Storybook with visual regression testing...
```

### Code review
```
You: "Review this component for accessibility"

Claude Code: Given your track record of improving Lighthouse accessibility 
scores from 78 to 95, here are some enhancements: Add ARIA labels, ensure 
keyboard navigation, use semantic HTML...
```

### Project ideas
```
You: "What portfolio project would help me stand out?"

Claude Code: Given your background in performance optimization (reducing bundle 
sizes by 40% and page load times by 2.3s), a case study project demonstrating 
Core Web Vitals improvements would be impressive...
```

## Maintenance

Keep your profile updated:
- **resume.md**: Update when you gain new experience or skills
- **career-goals.md**: Revise as your objectives evolve
- **SKILL.md**: Generally doesn't need updates unless you want to change how Claude uses your info

## Privacy Note

This skill stores your professional information locally. It's only accessible to:
- Claude Code running on your machine
- Any collaborators who have access to your skill directory

Your information is NOT:
- Uploaded to any cloud service (unless you choose to sync it)
- Shared with other Claude users
- Used for training AI models

## Troubleshooting

**Claude Code doesn't seem to use the skill:**
- Verify the skill is in the correct directory
- Check that SKILL.md has the correct filename (not SKILL.md.txt)
- Restart Claude Code
- Try explicitly mentioning: "Use my professional profile skill"

**Want to disable temporarily:**
- Rename the skill directory (e.g., `professional-profile.disabled`)
- Claude Code will skip it

## Tips for Maximum Impact

1. **Keep career-goals.md updated** - The more specific your goals, the better Claude can help
2. **Update resume.md regularly** - Add new projects and skills as you gain them
3. **Be specific in your requests** - "Help me build a portfolio project" works better than "What should I code?"
4. **Combine with other skills** - Use alongside framework-specific skills for best results

## Questions?

If Claude Code isn't using the skill as expected, try:
- Asking explicitly: "Based on my professional profile, suggest..."
- Checking the SKILL.md file for any formatting errors
- Ensuring all three files are in the same directory

---

Enjoy having your professional context available to Claude Code! 🚀
