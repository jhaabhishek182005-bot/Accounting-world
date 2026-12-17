ACCOUNTING WORLD – NETLIFY DEPLOY

Folder structure (isko aise hi rakhna):
  public/index.html              <- website
  netlify/functions/posts.mjs    <- posts + photo save karne wala backend
  netlify.toml                   <- Netlify settings
  package.json                   <- backend dependency

DEPLOY (GitHub se – sabse aasan):
 1. github.com par new repository banao, is zip ke andar ki saari files/folders upload karo.
 2. app.netlify.com -> Add new site -> Import an existing project -> GitHub -> repo chuno -> Deploy.
 3. Deploy hone ke baad site kholo, logo par 3 baar tap karo, password daalo, post karo.

NOTE: Sirf index.html drag-drop karoge to posts/photo save nahi honge (backend chahiye).

PASSWORD BADALNA (optional):
 Netlify -> Site configuration -> Environment variables -> ADMIN_PASSWORD = naya password -> Redeploy.
