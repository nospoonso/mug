mug.wtf site

Upload everything in this folder to the root of mug.wtf. Keep the fonts folder next to the pages.

Pages
  index.html            landing: MUG logo + "find out if you mog." + App Store badge, dead centre, near black #050505
  terms.html            terms (DRAFT, not linked yet, hidden from Google: fill [brackets], lawyer review)
  privacy.html          privacy policy (DRAFT, not linked yet, hidden from Google: fill [brackets], lawyer review)
  404.html              not-found page (set it as the 404 page on your host)

Brand
  mug.svg               MUG logo, outlined, gradient (big use)
  mug-green.svg         MUG logo, flat green (anything under ~40px tall)
  app-store-badge.svg   Apple's official badge, unchanged

Icons
  all use the MUG gradient: #C6FFDA → #8FFFB2 10% → #37FE77 36% → #1FBF5A
  favicon.ico           browser tab (16/32/48/64)
  favicon.png           32x32 tab icon
  apple-touch-icon.png  180x180, iPhone home screen
  icon-192.png          Android / web app
  icon-512.png          Android / web app
  app-icon-1024.png     App Store master
  site.webmanifest      name, colours, icons

Share
  og.png                1200x630 link preview (X, iMessage, Discord)

fonts/                  MUGSY (text). MUG-Regular is kept for later, the logo is the SVG.

Before going live
  1. index.html: replace https://apps.apple.com/app/idXXXXXXXXXX with the real App Store link,
     and uncomment the apple-itunes-app line with the real app id.
  2. terms.html + privacy.html: fill every [bracket], get legal review (00-NS).
  3. Set up support@mug.wtf and privacy@mug.wtf.
  4. Confirm the MUGSY licence covers a public website, or switch the text to Inter.
