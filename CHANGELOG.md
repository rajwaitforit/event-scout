# Changelog

## [1.1.0] - 2026-02-17

### Added
- Fallback handling: x-research skill is now optional, falls back to web_search with `site:x.com` queries
- Error handling throughout all workflow phases (search failures, verification failures, registration failures)
- Dependency declaration in SKILL.md frontmatter (`dependencies`, `tools`)
- Event links required in output format
- Confidence minimums for each tier (🔥/✅/👀)
- Report summary section (sources used, availability notes)
- Timing strategy in search-strategy.md
- Posh and Fever platform guides in platforms.md
- Failure modes documented for each platform
- CHANGELOG.md
- .gitignore

### Changed
- SKILL.md: Rewrote Phase 2 with explicit fallback behavior and minimum source requirements
- SKILL.md: Phase 3 now handles page-load failures and marks events as unverified
- SKILL.md: Phase 5 now reports registration failures with direct links
- SKILL.md: Phase 6 output format now includes event link
- README.md: Rewritten with badges, requirements section, limitations section, accurate install instructions
- platforms.md: Added Posh, Fever platforms; added failure modes to existing platforms
- search-strategy.md: Added year to all query patterns; added timing strategy; expanded red flags

### Fixed
- README.md: Replaced `openclaw skill install` (doesn't exist) with git clone instructions
- SKILL.md: x-research dependency now declared and fallback documented
- search-strategy.md: Queries now include year to prevent stale results

## [1.0.0] - 2026-02-16

### Added
- Initial release
- Core 6-phase workflow (Understand → Discover → Verify → Score → Register → Report)
- Platform guides for Luma, Eventbrite, Partiful, Direct Brand Sites, Meetup
- Search strategies for Sports, Music, Tech/Culture, Art/Fashion events
