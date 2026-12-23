# Docker sign-in

Add this local mixin alongside Chromium Display and an app kit that redirects to Docker ID. The app supplies its own callback host. The sign-in kit allows login.docker.com, cdn.auth0.com, www.docker.com and Google Fonts over HTTPS. All processes in the sandbox gain access to those hosts. It does not configure Docker CLI credentials, Google or GitHub login, corporate SSO or third-party challenges.

## Test with Docker Community Forums

From this directory with the adjacent Docker Forums sources available, run

```sh
sbx kit validate ./docker-signin &&
sbx create codex --name preview-forums-docker-id --display --skills off \
  --kit-arg automation=off --kit docker.io/olegselajev241/sbx-chromium-display:2.2.7 \
  --kit ./docker-signin --kit ../docker-forums-sbx-kit/docker-forums &&
sbx run --name preview-forums-docker-id
```

For the existing preview, run only the last line. Manual mode disables browser tools. Codex retains shell access to the profile. Use a trusted sandbox and enter credentials and verification codes only in the browser.

1. Open [Docker Forums](https://forums.docker.com/latest) and select Log In.
2. Confirm the Docker ID form is on login.docker.com. Use a personal Docker ID and complete verification yourself.
3. Check that you return to forums.docker.com with the expected account menu. Stop if prompted to create or link a new account unexpectedly.
4. Reload the page and check the same account is active. If blocked, record only the step, hostname and port. Keep redirect URLs, codes and cookies private.

An anonymous HTTP check reached the identifier form via /auth/oidc with cookies enabled and loaded the Auth0 CSS and JavaScript. Password, MFA and callback checks require the manual test above.

## Release status

Experimental. Anonymous HTTP checks covered the entry page or service. Account verification, challenges and session persistence still need interactive testing. Report issues with the step and hostname only. Keep credentials, cookies and redirect URLs private.
