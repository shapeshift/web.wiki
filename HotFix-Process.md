Hot Fixes should be made against main to avoid having to release code that is in develop and may not be have gone through the full release process.

Currently we do not have the release script built out to support a hot fix, but documenting the process here so we all follow the same procedure:

1. branch off of main
2. fix your issue on this branch and open PR against main
3. once merged to main, merge main into private, develop, and release (no PR is required for this)