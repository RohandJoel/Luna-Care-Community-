# LunaCare Community: anonymous health Q&A

The community part of [LunaCare](https://github.com/RohandJoel/LunaCare), a menstrual health learning site. People can ask questions, reply and share experiences without showing their name.

- **Live demo:** https://lunacare-community.vercel.app/
- **LunaCare main site:** [repo](https://github.com/RohandJoel/LunaCare) and [live demo](https://luna-flow-smoky.vercel.app)

## Features

- **Discussions:** anyone can read them without an account.
- **Posts and replies:** signed-in users can post and reply under their username or as "Anonymous", and like posts.
- **Resources and stories:** a resource library and personal stories, for signed-in users.
- **Saved posts:** signed-in users can keep posts to read later.

"Anonymous" hides the name from other users. The post is still linked to the account in the database.

The member and discussion counts on the home page are placeholders until the live numbers load.

## Built with

HTML, CSS and JavaScript, with Firebase Authentication and Cloud Firestore for accounts and data. Hosted on Vercel.

## Run it locally

```bash
git clone https://github.com/RohandJoel/Luna-Care-Community-.git
cd Luna-Care-Community-
python3 -m http.server 8000
```

Then open http://localhost:8000. To use your own Firebase project, replace the values in `js/firebase-config.js`.

## My role

I designed the flows and screens in Figma and built the front end and the Firebase data model.

Part of my portfolio: https://portfoliorohanjoel.netlify.app
