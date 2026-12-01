Social App (Route Posts)

A LinkedIn-style social networking front-end built with React 19 and TypeScript. Users can register, log in, publish posts with images, comment, bookmark, and manage their profile.

Live demo: https://social-app-eo43.vercel.app/

You can create your own account from the Register tab and log in right away.

Features

Token-based authentication with protected routes (token kept in localStorage)

Register and login forms validated with React Hook Form and Zod (password strength, minimum age 18, confirm-password match)

Feed and Community views, plus a post details page

Create, edit and delete posts, with image upload

Comments: create, edit and delete, with image upload and an emoji picker

Bookmark / save posts

Profile page with profile photo upload

Settings page with change password

Data fetching and cache updates with TanStack Query (targeted invalidation so the feed stays in sync after each change)

Toast notifications and loading states

SPA route rewrites for Vercel deployment

Tech stack

React 19, TypeScript, Vite

React Router 7

TanStack Query

Axios

React Hook Form, Zod

Tailwind CSS 4, HeroUI

react-hot-toast, emoji-picker-react, Font Awesome

Backend

This project is a front-end only. It consumes the Route Academy posts API (https://route-posts.routemisr.com), which is not part of this repository.

Getting started

Requirements: Node.js 20+ and npm.

git clone https://github.com/AdhamAmir888/Social-App.git
cd Social-App
npm install
npm run dev

Other scripts:

npm run build # type-check and build for production
npm run preview # preview the production build
npm run lint # run ESLint

Project structure

src/
Components/ Home, Login, Register, Profile, PostCard, PostDetails,
TheComments, CreatePost, Setting, Navbar, Layout,
ProtectRoute, ErrorPage
Context/ AuthContext (token and auth state)
Interface/ TypeScript types
App.tsx Routes

Known limitations

The layout is designed for desktop and is not fully responsive yet.

Like, Share and the post privacy dropdown are UI only for now.

"Suggested Friends" is placeholder data.

Author

Adham Amir, https://github.com/AdhamAmir888
