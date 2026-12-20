# awesome-alpinejs

Alpine.js resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [alpinejs.dev/start-here](https://alpinejs.dev/start-here)
- [alpinejs.dev/directives/data](https://alpinejs.dev/directives/data)
- [alpinejs.dev/plugins/focus](https://alpinejs.dev/plugins/focus)
- [alpinejs/alpine](https://github.com/alpinejs/alpine)

## Practical comparison

Create two dropdowns. Opening one must leave the other state independent and Escape must close the active menu.

Compare component-local state with a global store for coordinating exclusivity.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
