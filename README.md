# My Todo App 📝

hey guys! this is my todo app project that i made using react. i learned alot from code with harry bhai and finally made this project myself. thanks alot to him because of his tutorials i was able to make this.

## What is this?

this is a simple todo app where you can add tasks, edit them, delete them and mark them as complete. its made with react and looks pretty good with tailwind css.

## Technologies Used

- **React** - for making the frontend
- **Tailwind CSS** - for styling (looks much better than normal css)
- **React Icons** - for icons like edit and delete buttons
- **UUID** - for generating unique ids for each todo
- **Vite** - for development server (much faster than create-react-app)

## How to run this project

first you need to have node.js installed on your computer. then follow these steps:

1. clone this repository
```bash
git clone <your-repo-url>
cd todo-app
```

2. install all the packages
```bash
npm install
```

3. start the development server
```bash
npm run dev
```

4. open your browser and go to `http://localhost:5173` (or whatever port it shows)

## What packages are installed?

here are the main packages i used:

- `react` - the main library
- `react-dom` - for rendering react components
- `tailwindcss` - for styling
- `react-icons` - for icons
- `uuid` - for unique ids
- `autoprefixer` - needed for tailwind to work properly
- `vite` - development server

## Features

- ✅ Add new todos
- ✅ Edit existing todos
- ✅ Delete todos
- ✅ Mark todos as complete/incomplete
- ✅ Responsive design (works on mobile too)
- ✅ Nice looking UI with tailwind

## Problems i faced

1. **Tailwind not working** - had to create postcss.config.js file and install autoprefixer
2. **React icons error** - forgot to install react-icons package
3. **UUID error** - needed to install uuid package for generating unique ids

## File Structure

```
src/
  components/
    Navbar.jsx
  App.jsx
  main.jsx
  index.css
postcss.config.js
tailwind.config.js
```

## What i learned

- how to use react hooks like useState and useEffect
- how to setup tailwind css with vite
- how to use react icons
- how to generate unique ids with uuid
- 

## Credits

big thanks to **Code with Harry** bhai for his amazing tutorials. without his videos i would never be able to make this project. his way of teaching is really good and easy to understand.

## Future improvements

- add local storage to save todos
- add categories for todos
- add due dates
- add priority levels
- maybe add dark mode

## Screenshots

(you can add screenshots here later)

---

made with ❤️ by me (with help from code with harry tutorials)

if you like this project please give it a star ⭐
