# Browser integration

> Planned capability; packaging and browser compatibility must be validated before release.

Browser integration is optional. Continium uses an extension and a Native Messaging host to transfer eligible downloads to the desktop application. Chrome and Edge are the primary Chromium targets; Firefox requires its own compatible package. Other browsers are conditional.

## Setup

- Obtain the extension only from a link or asset listed in the official release notes.
- Follow the browser-specific instructions shipped with the release. A Chromium unpacked package may require Developer mode; a Firefox package must satisfy its signing/install requirements. Do not disable browser security controls to force installation.
- Enable integration in Continium and confirm the connection. Grant only the permissions required for sites you intend to use.
- Test with a harmless authorized file before enabling automatic interception.

## Use and limitations

Use the browser context menu or automatic capture if enabled. Downloads requiring unsupported authentication, POST bodies, blob URLs, or restricted access may remain in the browser. Do not expect universal site compatibility. If a signed link expires, use Refresh Download Address and follow the validation decision; a replacement URL alone does not establish identical content.

## Repair or removal

If the executable moves, repair the Native Messaging registration from the app using the release-specific instructions. Disable automatic capture or remove integration before deleting the executable; uninstall the extension through browser settings. Do not manually change registry entries unless following verified instructions.
