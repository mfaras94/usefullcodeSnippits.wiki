```javascript
const toggleThemeBtn = document.querySelector(".toggle-theme");
const prefersScheme = window.matchMedia(
  "(prefers-color-scheme: light)"
).matches;

function setTheme(theme) {
  document.documentElement.setAttribute("data-theme", theme);
  localStorage.setItem("theme", theme);
}

toggleThemeBtn.addEventListener("click", () => {
  const currentTheme = document.documentElement.getAttribute("data-theme");
  const targetTheme = currentTheme === "light" ? "dark" : "light";
  setTheme(targetTheme);
});

const saved = localStorage.getItem("theme");
if (saved) {
  setTheme(saved);
} else {
  setTheme(prefersScheme ? "light" : "dark");
}



```