This extension bundles Arduino CLI to simplify setup for new users. Whenever Arduino releases a new version of Arduino CLI, take the following steps to update the bundled version:

1. Update [the version number in `build/assets.json`](https://github.com/microsoft/vscode-arduino/blob/main/build/assets.json#L2) to reflect [the tag associated with the Arduino CLI release on GitHub](https://github.com/arduino/arduino-cli/releases).
2. Update all asset names in `build/assets.json` to reflect the new version number.
3. Download all assets from GitHub, compute SHA256 hashes of the assets, and update the hash values in `build/assets.json`.
4. If Arduino CLI supports new platforms (that VS Code also supports) in the new release, add new asset entries for these new platforms.
5. Update [`cgmanifest.json`](https://github.com/microsoft/vscode-arduino/blob/main/cgmanifest.json) with new URLs to all assets.
6. If list of supported platforms has changed, [update this mapping of platform names to executable names](https://github.com/microsoft/vscode-arduino/blob/8555430d41a502ba7c81c436740bae5b7ad8f8b9/src/arduino/arduinoSettings.ts#L47-L55).
7. Create and merge a PR with these changes.
8. Download the source code archive for the new Arduino CLI release, verify that it contains a `LICENSE.txt` file, and then upload the archive to the Microsoft Third Party Source disclosure portal.