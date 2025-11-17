# CLAUDE.md - AI Assistant Guide

**Project:** @arindam1729/mediumblog
**Last Updated:** November 17, 2025
**Purpose:** Guide for AI assistants working on this codebase

---

## Project Overview

### What This Is

`@arindam1729/mediumblog` is an NPM package that provides a simple JavaScript wrapper for posting blog articles to Medium via the Medium API. It's a utility library designed to be imported into Node.js applications.

### Core Functionality

- **Single Export:** `postBlog(article, ApiKey, [UserID])`
- **Purpose:** Simplify Medium API integration for automated blog posting
- **Target Users:** Node.js developers, content automation tools, CMS integrations

### Package Information

- **Package Manager:** npm
- **Published Name:** `@arindam1729/mediumblog`
- **Current Version:** 1.0.1
- **License:** MIT
- **Main File:** `index.js`
- **Primary Dependency:** axios

---

## Codebase Structure

### Directory Layout

```
mediumblog/
├── .git/                    # Git version control
├── .gitignore               # Excludes: node_modules/
├── .npmignore               # NPM publish exclusions
├── README.md                # User-facing documentation
├── UPDATES.md               # Status report (if exists)
├── CLAUDE.md                # This file - AI assistant guide
├── index.js                 # Main module - THE ONLY SOURCE FILE
├── package.json             # NPM configuration & metadata
└── package-lock.json        # Dependency lock file
```

### Key Files Explained

#### `index.js` (The Entire Codebase)

**Lines:** 31 total
**Exports:** `{ postBlog }`

```javascript
Structure:
  Lines 1-9:   Imports and JSDoc
  Lines 11-29: postBlog() async function
  Line 31:     module.exports
```

**Function Signature:**
```javascript
async function postBlog(article, ApiKey)
```

**Known Issues:**
- ⚠️ **CRITICAL:** References undefined `UserID` variable on line 13
- ⚠️ JSDoc incorrectly mentions "dev.to API" (should be "Medium API")

#### `package.json`

**Important Fields:**
- `name`: "@arindam1729/mediumblog" (scoped package)
- `version`: "1.0.1"
- `main`: "index.js" (entry point)
- `scripts.start`: "node index.js" (not useful for a library)
- `dependencies`: Only axios@^1.6.8

#### `README.md`

**Structure:**
1. Package description
2. Installation instructions
3. Usage examples
4. API documentation
5. License

**Known Issues:**
- Contains "dev.to API" references (should be "Medium API")
- Missing UserID parameter in examples
- No guide for obtaining Medium API credentials

---

## Development Workflow

### For Bug Fixes

1. **Branch Naming:** Use `fix/description` or Claude session branches like `claude/fix-userid-bug-<session-id>`
2. **Make Changes:** Edit `index.js` directly (it's the only source file)
3. **Update Docs:** Always update README.md to match code changes
4. **Version Bump:** Update version in package.json following semver:
   - Bug fixes: Patch version (1.0.x)
   - New features: Minor version (1.x.0)
   - Breaking changes: Major version (x.0.0)
5. **Commit:** Clear, descriptive commit messages
6. **Push:** Push to feature branch

### For New Features

1. **Plan First:** Consider if it fits package scope (Medium API only)
2. **Update Function:** Modify `postBlog()` or add new exports
3. **Add JSDoc:** Document all parameters and return values
4. **Update README:** Add usage examples for new features
5. **Consider Breaking Changes:** Will this break existing users?
6. **Version Appropriately:** Likely a minor version bump

### For Documentation

1. **README.md:** User-facing, installation, and usage
2. **UPDATES.md:** Project status and progress tracking
3. **CLAUDE.md:** This file - for AI assistants
4. **JSDoc Comments:** Code-level documentation in index.js

---

## Key Conventions & Standards

### Code Style

- **Module System:** CommonJS (`require`/`module.exports`)
- **Async Pattern:** async/await (not callbacks)
- **Error Handling:** try/catch blocks
- **Indentation:** 2 spaces (not tabs)
- **Quotes:** Single quotes for strings
- **Semicolons:** Used consistently

### Naming Conventions

- **Functions:** camelCase (`postBlog`)
- **Variables:** camelCase (`article`, `ApiKey`)
- **Constants:** SCREAMING_SNAKE_CASE for true constants
- **Exported Functions:** Descriptive, verb-based names

### Documentation Standards

- **JSDoc Required:** All exported functions must have JSDoc
- **Parameter Types:** Specify types in JSDoc (@param {Type})
- **Return Types:** Specify return types (@returns {Type})
- **Examples:** Include @example tags for complex functions

### Commit Message Format

Follow conventional commits:
```
type: brief description

Optional longer description

Examples:
  fix: resolve UserID undefined error
  feat: add support for draft posts
  docs: correct API references from dev.to to Medium
  chore: update axios to 1.7.0
```

**Types:**
- `fix:` Bug fixes
- `feat:` New features
- `docs:` Documentation only
- `chore:` Maintenance (deps, build)
- `refactor:` Code changes without behavior change
- `test:` Adding tests

---

## Critical Issues to Know

### 🔴 CRITICAL: Undefined UserID Bug

**Location:** `index.js:13`

```javascript
const url = `https://api.medium.com/v1/users/${UserID}/posts`;
```

**Problem:** `UserID` is referenced but never defined as a parameter or variable.

**Impact:** Package will throw `ReferenceError: UserID is not defined` when called.

**Fix Required:**
```javascript
// Current (broken):
async function postBlog(article, ApiKey) {

// Should be:
async function postBlog(article, ApiKey, UserID) {
```

**When Fixing:**
1. Add UserID parameter to function signature
2. Update JSDoc @param to include UserID
3. Update README.md examples to show UserID usage
4. Consider validation for UserID format
5. Bump version to 1.0.2 (patch fix)

### 🟡 MEDIUM: Documentation Inconsistencies

**Files Affected:** index.js, README.md

**Issue:** Multiple references to "dev.to API" when package is for Medium API

**Locations to Fix:**
- `index.js:4` - JSDoc comment
- `index.js:7` - JSDoc @param description
- `README.md:39` - API key instruction
- `README.md:71` - API reference section

**Fix:** Global find/replace "dev.to" → "Medium"

### 🟡 MEDIUM: Poor Error Handling

**Location:** `index.js:26-28`

**Issue:** Errors are logged but not re-thrown or returned

**Impact:** Calling code cannot properly handle failures

**Recommended Fix:**
```javascript
catch (error) {
    console.error('Error posting to Medium:', error.message);
    throw error; // Re-throw for caller to handle
}
```

---

## AI Assistant Guidelines

### When Making Changes

1. **Always Read First:** Use Read tool to check current state before editing
2. **Preserve Style:** Match existing code style (2 spaces, single quotes, etc.)
3. **Update All Docs:** If you change code, update README.md and JSDoc
4. **Version Bumps:** Update package.json version following semver
5. **Test Validity:** Ensure JavaScript syntax is valid (no linting, but must be valid)
6. **Backward Compatibility:** Avoid breaking changes unless necessary

### When Fixing the UserID Bug

**Required Steps:**
1. Add UserID parameter to function signature
2. Update JSDoc with new parameter
3. Update README.md installation example
4. Update README.md usage example
5. Update README.md API section
6. Add note about where to find UserID
7. Bump version to 1.0.2 in package.json
8. Commit with message: "fix: add missing UserID parameter"

### When Adding Features

**Consider:**
- Does this belong in this package? (Medium API scope only)
- Is it a breaking change? (Would it break existing code?)
- Does it need new dependencies? (Keep minimal)
- Is the API intuitive? (Easy to use correctly)
- Is it well-documented? (Examples in README)

**Don't:**
- Add features outside Medium API scope
- Add unnecessary dependencies
- Make breaking changes without major version bump
- Add features without documentation

### When Writing Documentation

**README.md:**
- Write for end users (developers using the package)
- Include working code examples
- Show both successful and error cases
- Link to Medium API documentation
- Keep it concise but complete

**JSDoc:**
- Specify exact types
- Include examples for complex functions
- Document exceptions/errors that can be thrown
- Link to related functions or external docs

**UPDATES.md:**
- Maintain as a living document
- Update after significant changes
- Track what's working and what's not
- Prioritize remaining work

---

## Medium API Integration

### API Endpoint Used

```
POST https://api.medium.com/v1/users/{userId}/posts
```

### Authentication

**Method:** Bearer token in Authorization header

**Header Format:**
```
Authorization: Bearer {integration_token}
```

### Required Article Fields

Based on Medium API documentation:

```javascript
{
  title: String,           // Required
  contentFormat: String,   // "html" or "markdown"
  content: String,         // Required - the post body
  canonicalUrl: String,    // Optional
  tags: Array<String>,     // Optional - max 5 tags
  publishStatus: String    // "public", "draft", or "unlisted"
}
```

### Getting Credentials

**Integration Token (ApiKey):**
1. Log in to Medium.com
2. Go to Settings → Security and apps
3. Create new Integration token
4. Copy token (shown once only)

**User ID:**
1. Use token to GET https://api.medium.com/v1/me
2. Extract `id` field from response
3. Use this ID in posts endpoint

**Note:** Package currently requires manual UserID lookup. Future enhancement could auto-fetch this.

---

## Testing Guidance

### Current State

⚠️ **No tests exist** - This is a major gap

### Recommended Test Structure

```
tests/
├── unit/
│   └── postBlog.test.js      # Unit tests with mocked axios
└── integration/
    └── api.test.js            # Integration tests (requires real API key)
```

### Test Framework Recommendation

**Jest** - Widely used, good mocking, async support

```json
"devDependencies": {
  "jest": "^29.0.0"
}
```

### What to Test

**Unit Tests:**
- Function accepts correct parameters
- Constructs proper API URL
- Sets correct headers
- Handles axios response correctly
- Handles axios errors correctly
- Validates required parameters

**Integration Tests:**
- Successfully posts to Medium (with test account)
- Handles invalid API key
- Handles invalid UserID
- Handles malformed article object

---

## Dependency Management

### Current Dependencies

**Production:**
- `axios@^1.6.8` - HTTP client

**Audit:**
- Run `npm audit` before releases
- Update axios if security vulnerabilities found
- Keep caret (^) for minor/patch updates

### Adding Dependencies

**Questions to Ask:**
1. Is it really needed? (Prefer standard library)
2. Is it well-maintained? (Recent commits, active issues)
3. Is it popular/trusted? (Download stats, GitHub stars)
4. What's the size impact? (Keep package small)
5. Are there lighter alternatives?

**For this package:** Keep dependencies minimal. It's a simple API wrapper.

---

## Release Process

### Pre-Release Checklist

- [ ] All changes tested manually
- [ ] README.md updated
- [ ] UPDATES.md updated if exists
- [ ] Version bumped in package.json
- [ ] Commit messages are clear
- [ ] No console.log statements in code
- [ ] No API keys or secrets in code

### Version Numbering (Semver)

**Format:** MAJOR.MINOR.PATCH (e.g., 1.0.2)

- **MAJOR (1.x.x):** Breaking changes (incompatible API changes)
- **MINOR (x.1.x):** New features (backward compatible)
- **PATCH (x.x.1):** Bug fixes (backward compatible)

**Examples:**
- Fix UserID bug: `1.0.1` → `1.0.2` (PATCH)
- Add new parameter (optional): `1.0.2` → `1.1.0` (MINOR)
- Change function signature (breaking): `1.1.0` → `2.0.0` (MAJOR)

### Publishing to NPM

```bash
# Login (if not already)
npm login

# Publish (from main/master branch)
npm publish

# For scoped packages (like @arindam1729/mediumblog)
npm publish --access public
```

**Note:** Only package owner can publish. AI assistants should prepare for release but not publish.

---

## Common Tasks Quick Reference

### Fix the UserID Bug

```javascript
// File: index.js, Line 11
// Change from:
async function postBlog(article, ApiKey) {

// Change to:
async function postBlog(article, ApiKey, UserID) {
```

Then update all documentation.

### Update Documentation from dev.to to Medium

```bash
# Search for all instances
grep -r "dev.to" *.md index.js

# Replace in each file manually or:
# sed -i 's/dev\.to/Medium/g' README.md
# sed -i 's/dev\.to/Medium/g' index.js
```

### Add Parameter Validation

```javascript
// Add at start of postBlog function:
if (!article || typeof article !== 'object') {
  throw new Error('Article must be an object');
}
if (!ApiKey || typeof ApiKey !== 'string') {
  throw new Error('ApiKey must be a string');
}
if (!UserID || typeof UserID !== 'string') {
  throw new Error('UserID must be a string');
}
```

### Improve Error Handling

```javascript
// Change catch block from:
catch (error) {
    console.error(error);
}

// To:
catch (error) {
    if (error.response) {
      // API responded with error status
      throw new Error(`Medium API error: ${error.response.status} - ${error.response.data.message || 'Unknown error'}`);
    } else if (error.request) {
      // Request made but no response
      throw new Error('No response from Medium API - check network connection');
    } else {
      // Error setting up request
      throw new Error(`Request error: ${error.message}`);
    }
}
```

---

## Project History

### Commit History

1. **7d18f1c** - "first commit"
   - Initial repository setup

2. **334039a** - "fest: added info"
   - Core functionality added
   - (Note: Typo in commit message - "fest" should be "feat")

3. **b6a5799** - "fix: Readme"
   - README documentation updates

4. **8eef191** - "v1.0.1"
   - Version bump to 1.0.1
   - Published to npm

### Development Timeline

- **Initial Development:** Basic wrapper created
- **Current State:** Published but has critical UserID bug
- **Needs:** Immediate bug fix release (1.0.2)

---

## Future Enhancements (Ideas)

### High Priority

1. Fix UserID bug (CRITICAL)
2. Add comprehensive tests
3. Add TypeScript definitions (.d.ts)
4. Improve error handling with specific error types

### Medium Priority

5. Auto-fetch UserID from API token
6. Add article object validation
7. Support for updating existing posts
8. Support for listing user's posts
9. Better documentation with real examples

### Low Priority

10. CLI tool for posting from command line
11. Support for uploading images
12. Rate limiting and retry logic
13. Webhook integration for post notifications

---

## External Resources

### Medium API Documentation

- **Official Docs:** https://github.com/Medium/medium-api-docs
- **Authentication:** https://github.com/Medium/medium-api-docs#authentication
- **Create Post:** https://github.com/Medium/medium-api-docs#creating-a-post

### Related Tools

- **Axios Docs:** https://axios-http.com/docs/intro
- **NPM Publishing:** https://docs.npmjs.com/cli/v9/commands/npm-publish
- **Semver:** https://semver.org/

### Useful Commands

```bash
# Install dependencies
npm install

# Run main file (not useful for library)
npm start

# Check for security vulnerabilities
npm audit

# Update dependencies
npm update

# Publish to npm
npm publish
```

---

## Questions AI Assistants Should Ask

When making significant changes, confirm:

1. **For Bug Fixes:**
   - "Should I bump the version to 1.0.2 after fixing this bug?"
   - "Should I maintain backward compatibility or is a breaking change okay?"

2. **For Features:**
   - "Would you like me to add tests for this feature?"
   - "Should this be a minor version bump (1.1.0)?"
   - "Do you have Medium API credentials to test with?"

3. **For Documentation:**
   - "Should I update UPDATES.md to reflect these changes?"
   - "Would you like me to add more detailed examples?"

4. **For Publishing:**
   - "Are you ready to publish to npm, or should I just prepare the changes?"
   - "Have you reviewed all changes before publishing?"

---

## Summary for Quick Onboarding

**TL;DR:**
- **What:** NPM package for posting to Medium API
- **Language:** JavaScript (CommonJS, async/await)
- **Files:** Basically just `index.js` (31 lines)
- **Critical Bug:** UserID undefined on line 13
- **First Task:** Fix UserID bug, update docs, release 1.0.2
- **Style:** 2 spaces, single quotes, JSDoc comments
- **Testing:** None (needs to be added)
- **Docs:** README.md for users, CLAUDE.md for AI assistants

**Ready to Work?**
1. Read index.js to understand current code
2. Check UPDATES.md for known issues
3. Make changes following conventions above
4. Update README.md to match code changes
5. Commit with clear message
6. Ask user before publishing to npm

---

**End of CLAUDE.md** - Last updated: November 17, 2025
