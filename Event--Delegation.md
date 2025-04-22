```javascript

document.addEventListener("click", (e) => {
  const target = e.target.closest(".button");
  if (!target) return;
  const Item = target.closest(".item");
  Item.remove();
})

```