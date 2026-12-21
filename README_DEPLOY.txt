POWERHIVE PREPARE - corrected source package

Contents:
- index.html: existing page with the PowerHive logo sizing/spacing corrected.
- assets/powerhive-logo.png: transparent PowerHive logo.
- assets/hr-welcome.webp, assets/ceo-welcome.webp, assets/company-story.webp: card artwork extracted from the screenshots supplied in this chat.
- assets/vikramsolar-logo.png: footer mark extracted from the supplied screenshot.

Important:
This package is based on the uploaded index.html and screenshots. The three card images and footer logo are screenshot-derived assets, so they may be less crisp than the original source files. Test the page before replacing the live deployment.

To deploy to the existing Vercel project, use Vercel CLI from this folder:
1. Install Node.js if it is not already installed: https://nodejs.org/
2. Open Command Prompt in this folder.
3. Run: npm install -g vercel
4. Run: vercel login
5. Run: vercel link
6. Select the existing team VSL PowerHive and project powerhive_prepare when prompted.
7. Run: vercel --prod

Do not delete the existing Vercel project or change its domain.
