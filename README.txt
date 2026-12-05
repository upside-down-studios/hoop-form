HOOP FORM - live basketball shot coach
======================================

Upload this whole folder, exactly as it is, to any web host that serves pages over HTTPS.
The camera only works over https:// (or on localhost).

Quickest options
----------------
1. Netlify: log in at app.netlify.com, go to Sites > "Add new site" > "Deploy manually",
   and drag this hoop-form folder onto the page. You get a link like https://something.netlify.app
2. Cloudflare Pages: Workers & Pages > Create > Pages > "Upload assets", then drop this folder in.
3. Your own site: upload the folder to a subfolder or subdomain, e.g. https://yoursite.com/hoop-form/

Keep the wasm and models folders next to index.html. The models are big (about 22 MB),
so the first load takes a few seconds. After that they are cached and the app also works offline.

On your Android phone
---------------------
1. Open the link in Chrome.
2. Tap "Start live coach" and allow the camera.
3. Optional: in the Chrome menu, choose "Add to Home screen" to install it like an app.

Prop the phone side-on, 4-6 m away, with the whole body in view. Every shot is spotted
automatically, scored, and coached out loud. Tap a shot to replay it with the skeleton
and ball path drawn over it.
