# Changelog

## [v0.1.1](https://github.com/runapi-ai/qwen-2.1-php/releases/tag/v0.1.1) - 2026-12-17

### Removed
- Remove the retired enable_safety_checker option from request parameter documentation.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [v0.1.0](https://github.com/runapi-ai/qwen-2.1-php/releases/tag/v0.1.0) - 2026-10-15

### Added
- Add the Composer package for Qwen 2.1 text-to-image and image editing; the content safety toggle is available on text-to-image only.
