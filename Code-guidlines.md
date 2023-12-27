To keep the best performance, do not concatenate classnames like this: `<div class="text-{{ error ? 'danger' : 'success' }}-light"></div>`. Tailwind can not detect such classes and therefore it will not be generated into the css file.

Read more [here](https://tailwindcss.com/docs/content-configuration#dynamic-class-names).