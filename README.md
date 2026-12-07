# mkbantu.github.io

My documentation portfolio for the IH/IE programme.

Live site: <https://mkbantu.github.io>

## Pages

| Page | File |
|---|---|
| Home | `index.html` |
| About | `about.html` |
| Git and GitHub | `assignments/week01-git.html` |
| Code editor | `assignments/week01-editor.html` |
| Building this website | `assignments/week02-website.html` |
| Public speaking | `public-speaking.html` |

## Structure

```
.
├── index.html
├── about.html
├── public-speaking.html
├── style.css
├── assignments/
│   ├── week01-git.html
│   ├── week01-editor.html
│   └── week02-website.html
└── images/
    ├── profile.jpg
    ├── assignments/
    └── public-speaking/
```

## How it is built

HTML and CSS with Bootstrap 5 (loaded from a CDN) for the layout and components.
One short `style.css` adds the details Bootstrap does not cover. The only JavaScript
is Bootstrap's bundle for the mobile menu; there are no custom scripts. The site is
published with GitHub Pages from the `main` branch, root folder.

## Credits

- Toastmasters International, *Competent Communication* (Item 225, Rev. 5/2015) —
  the public speaking objectives and evaluation criteria summarised on
  `public-speaking.html`.
- MDN Web Docs for HTML and CSS reference.
- GitHub Docs for Pages and SSH setup.
