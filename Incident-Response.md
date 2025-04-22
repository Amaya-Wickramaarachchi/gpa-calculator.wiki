# Incident Response Playbooks
## App Fails to Load
- Check Vercel logs for build errors.
- Verify `app/page.jsx`, `app/styles.css` exist.
- Redeploy via Vercel.

## GPA Calculation Error
- Check browser console (F12 > Console).
- Validate `calculateGpa` logic in `app/page.jsx`.
- Run `npm run test`.

## LocalStorage Failure
- Ensure browser supports LocalStorage.
- Check console for errors.