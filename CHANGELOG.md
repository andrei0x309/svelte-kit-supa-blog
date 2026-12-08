# Changelog

## v0.3.2 - 2026-12-08

- refactor theme to reduce code
- created common components ArticleListing, DocumentHead, Pagination

## v0.3.1 - 2026-11-14

- updated some dependencies including sveltekit to 3.2.x
- added various performance improvements
- added admin UI to force cache invalidation for widgets

## v0.3.0 - 2026-10-29

- migrated to SvelteKit 3
- updated and removed some dependencies
- added Biome in place of Eslint and Prettier
- removed some dependencies
- added manual SW and PWA configuration
- edited .env.example with new variables and unused variables

## v0.2.6 - 2025-09-07

- updated depencencies
- updated farcaster mini app config and profile button
- made a new component for sharing articles
- updated Jodit editor to latest major v4 version
- minor config changes
- improved sitemap generation

## v0.2.5 - 2025-05-09

- added backup action I made for supabase database
- other minor changes to improve accessibility and recommended practices

## v0.2.4 - 2025-04-24

- change farcaster mini app config
- added CI package
- added extended metadata for farcaster mini apps

## v0.2.3 - 2025-03-31

- added CSR for rendering edit link when logged in with admin or contribuitor role
- Other minor SEO improvements
- Deprecate V1 Farcaster frames in favor of Framecaster Frames V2 ( Mini Apps)

## v0.2.2 - 2025-03-27

- configured dark mode to work with tailwind v4
- deleted bunch of unused scss code
- triggerd global theme update so other components can react to it
- added preview link to admin menu
- added draft column to posts table in admin panel

## v0.2.1 - 2025-03-25

- migrated most of deprecated code
- started deprecating farcaster-frames-v1
- integrated basic farcaster-frames-v2
- added a cache to sitemap.xml
- deprecated 0xEcho comments
- added giscus comment system
- changed user profile display
- eliminated some unused dpendencies
- improved SEO
- improved 404 error handling
- added new config values
- added tunnel address to expose https dev server
- added farcaster v2 config system
- improved sitemap generation and tweaked priorities
- added demo role for viewing admin panel

## v0.2.0 - 2025-03-18

- Updated to latest Svelte 5 and SveleteKit
- Added a tip page
- Added a desktop menu
- Added a mobile menu
- Added link to a status page
- Updated all old SCSS
- Removed partytown temporarily
- Updated LICENSE file
- Various theme updates
- Updated to latest tailwindcss (4.x)

## v0.0.9 - 2024-07-25

The focus of modifications is to update dependencies, add error handling, and improve server responses.

- Detailed summary
- Updated Yarn configuration
- Added ipfs_source field to post.ts
- Modified error handling in various server files
- Updated .env.example with new API keys
- Added new types in fc-frame-post.ts
- Updated transitions in various components
- Updated redirects in static/\_redirects
- Added default error handling in server files
- Improved server responses in various server files
- Updated content source in Modal.svelte
- Updated content source in Comments.svelte
- Improved error handling in search and category server files
- Updated cron job execution in cron.ts
- Improved server redirect logic in hooks.server.ts
- Added new server functions for posts handling

<!--
URL: https://github.com/andrei0x309/svelte-kit-supa-blog/blob/main/CHANGELOG.md#changelog---v0.0.9---2024-07-25
-->

## v0.0.8 - 2024-07-19

The focus of modifications is to update configurations, add new files, and fix existing files.

_Detailed summary:_

- Updated Tailwind CSS configuration
- Updated Supabase session persistence
- Added redirects for blog URLs
- Updated robots.txt and sitemap.xml with dynamic generation
- Modified social links in the config
- Fixed layout and styling issues in various files

<!--
URL: https://github.com/andrei0x309/svelte-kit-supa-blog/blob/main/CHANGELOG.md#changelog---v0.0.8---2024-07-19
-->

## v0.0.7 - 2024-07-18

The focus of modifications is to enhance server-side functionality, add private secrets examples, update Svelte components, and integrates Partytown for optimized performance.

_Detailed summary:_

- Deleted unused files and directories
- Added private secrets examples
- Updated Svelte components for improved functionality
- Integrated Partytown for performance optimization
- Updated Vite config for Partytown integration
- Improved server-side functionality for cron jobs and sitemap generation

<!--
URL: https://github.com/andrei0x309/svelte-kit-supa-blog/blob/main/CHANGELOG.md#changelog---v0.0.7---2024-07-18
-->

## v0.0.6 - 2024-07-18

The focus of modifications is to update colors in the global Sass file, add loader sizes, refactor server-side logic, optimize image loading, and fetching and caching Goodreads data.

_Detailed summary:_

- Updated colors and added loader sizes in \_global.scss
- Refactored server-side logic in various files
- Optimized image loading in FeatureImage.svelte
- Added Goodreads data fetching and caching in widgets.ts
- Modified Article.svelte for better readability and performance
- Added Widget for displaying Goodreads data in the sidebar

<!--
URL: https://github.com/andrei0x309/svelte-kit-supa-blog/blob/main/CHANGELOG.md#changelog---v0.0.6---2024-07-18
-->

## v0.0.5 - 2024-07-17

The focus of modifications is to add Analytics integration, draft posts functionality, and author description display.

_Detailed summary:_

- Added Analytics integration
- Implemented draft posts loading and display
- Included author description in posts
- Updated post preview functionality

<!--
URL: https://github.com/andrei0x309/svelte-kit-supa-blog/blob/main/CHANGELOG.md#changelog---v0.0.5---2024-07-17
-->

## v0.0.4 - 2024-07-16

The focus of modifications is to update dependencies, add a new theme store, implement new features, and improve security measures across the codebase.

_Detailed summary:_

- Updated dependencies and added new ones for compatibility
- Added a new theme store to manage theme settings
- Implemented new features like comments and iframe for articles
- Enhanced security measures in the crypto module

<!--
URL: https://github.com/andrei0x309/svelte-kit-supa-blog/blob/main/CHANGELOG.md#changelog---v0.0.4---2024-07-16
-->

## v0.0.3 - 2024-07-13

Update focuses on adding user authentication features, updating database functions, and improving page logic in the admin settings section.

_Detailed summary:_

- Added password hashing for users
- Implemented alerts for error and success messages
- Updated settings tabs for categories and tags
- Modified server-side logic for loading categories and tags
- Improved post-related functionalities and data structures

<!--
URL: https://github.com/andrei0x309/svelte-kit-supa-blog/blob/main/CHANGELOG.md#changelog---v0.0.3---2024-07-13
-->

## v0.0.2 - 2024-07-11

- add basic user system
- add basic admin interface
- add multiple utils for auth, users, posts
- changes to dependencies
- changes to admin and app layout & styling
- added: components: `FeatureImage`, `Menu`, `Footer`, `Auth`, `Post`, `User`,
- changes to routes and page logic

<!--
URL: https://github.com/andrei0x309/svelte-kit-supa-blog/blob/main/CHANGELOG.md#changelog---v0.0.2---2024-07-11
-->

## v0.0.1 - 2024-07-09

- initial repository setup
- added intial README.md, BACKDROP_BUILD_ROADMAP.md, LICENSE, dependencies and minimal features, plans, roadmap and prototyping.
- added initial CHANGELOG.md

<!--
URL: https://github.com/andrei0x309/svelte-kit-supa-blog/blob/main/CHANGELOG.md#changelog---v0.0.1---2024-07-09
-->
