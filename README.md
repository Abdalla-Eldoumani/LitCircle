# LitCircle

A course team project. It's a book club site built with Next.js and Firebase, where you can find a club, join it, and talk about the book.

[![The dashboard after signing in: your clubs, new discussions and upcoming meetings](docs/dashboard.jpg)](https://www.youtube.com/watch?v=9qBycachZH0)

The site isn't online any more. These two videos show it working, and you can run it yourself.

- [Product demo](https://www.youtube.com/watch?v=9qBycachZH0)
- [Technical demo](https://youtu.be/bemb78hv1AQ)

## What works

You can sign up, sign in and reset your password. You can look for a club by name, genre, size or whether it's public, join it, and open its page. Your dashboard lists your clubs and their discussions. In a discussion you can post a message, react to one, and vote on the post. Moderators and admins can create a club, and moderators can edit one.

## What shows sample data

- The moderator dashboard. Its clubs, discussions and meetings are written into the page.
- The public discussions page. The five discussions are made up, and their links go nowhere.
- The contact moderators page. The club on it is made up, and the form doesn't send anything.

## What isn't finished

- Meetings. There's a tab and a card for them and nothing behind either.
- Starting a discussion. The code to save one is there, but no page calls it yet.
- Editing and deleting a message. The buttons don't change what's stored.
- A message you post shows up after you reload the page.

## Run it

You need Node and a Firebase project of your own with email sign-in and Firestore turned on. Put its web config in `.env.local`:

```
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=
```

Then put the rules on it. They keep people from reading each other's emails and from giving themselves a role.

```bash
npx firebase-tools login
npx firebase-tools deploy --only firestore:rules --project your-project-id
```

And start it.

```bash
npm ci
npm run dev
```

It opens on `http://localhost:3000`. New accounts have the role `user`. To see the other pages, change `role` to `moderator` or `admin` on your document in the `users` collection.
