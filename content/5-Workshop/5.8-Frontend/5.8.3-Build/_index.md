---
title: "Build the frontend"
weight: 3
chapter: false
pre: "<b>5.8.3. </b>"
---

Build the application into static hosting assets with the correct deployment environment settings.

Before each build, check Cognito settings, API endpoints and mock mode against [section 5.8.2](../5.8.2-connect-services/). For manual deployment, use the initial ZIP to create the app if the hosting URL is pending. After updating URL-dependent variables in [section 5.8.4](../5.8.4-amplify/#hosting), rebuild the application.

### Lab procedure

1. Open a terminal in the frontend directory.
2. Check environment variables.
3. Install any missing dependencies as described in [section 5.8.1](../5.8.1-source-code/).
4. Build the application.

   ```bash
   npm run build
   ```

5. Verify the `dist/` directory.
6. For manual deployment, package the build output into a ZIP file.

### Recorded deployment context

Check the required Node.js version and dependencies for the selected commit. Review the build log and the contents of `dist/` before deployment.
