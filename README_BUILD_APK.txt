CAMPUSOS — PHONE-ONLY CLOUD APK BUILD

This project includes a GitHub Actions workflow at:
.github/workflows/build.yml

Build on your phone using GitHub's cloud runner:
1. In Chrome, open https://github.com and sign in or create an account.
2. Create a NEW PUBLIC repository named CampusOS (public repositories can use GitHub-hosted Actions on the free plan; check current GitHub limits).
3. Upload the project files and folders from this ZIP to the repository root. Keep the folder structure exactly as shown.
   IMPORTANT: include the hidden .github/workflows/build.yml file. If Android's file picker hides .github, create it on GitHub:
   Add file -> Create new file -> enter .github/workflows/build.yml -> paste the workflow contents from the included file.
4. Commit the files to the main branch.
5. Open the repository's Actions tab.
6. Select "Build CampusOS APK" and tap "Run workflow" if it has not started automatically.
7. Wait for the run to finish successfully.
8. Open the completed workflow run, scroll to Artifacts, and download CampusOS-debug-apk.
9. Extract the downloaded artifact ZIP; it contains app-debug.apk.
10. Tap app-debug.apk to install. If Android prompts, allow your browser/file manager to install unknown apps.

The APK is a DEBUG build for personal testing, not a Play Store release. The build is performed by GitHub Actions in the cloud. Do not upload passwords, secrets, or private personal data into the repository.

If the workflow fails, open the failed run and share a screenshot of the error log so it can be diagnosed.
