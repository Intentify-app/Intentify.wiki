## How It Works?

Intentify uses a [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview) to run JavaScript, which is almost the same as Safari.

The biggest difference is that [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) is completely disabled in Intentify, allowing you to [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) anything without encountering errors.

## Why Intentify Is Better

Here is how Intentify is better than `Run JavaScript for Mac Automation`:

- Intentify runs a full-fledged JavaScript context, with Web APIs.
- Intentify can be used inline directly within Spotlight.
- Intentify can use html to render results and ask for input.
- Intentify supports asynchronous functions.
- Intentify runs pre-defined files, allowing you to use your favorite editor.

Here is how Intentify is better than `Run JavaScript on Active Safari Tab`:

- "Run JavaScript on Active Safari Tab" only works when you run the Shortcut inside Safari.

## Specifications

The simplest Intentify extension is a JavaScript snippet with a `main` function that returns a string.

```js
function main(input) {
  return input.toUpperCase();
}
```

The `input` parameter is the text entered by the user in Spotlight, which is an empty string by default.

To handle async requests, just use an [async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function):

```js
async function main(url) {
  const response = await fetch(url);
  const result = await response.text();
  return result;
}
```

To provide nicely rendered results, return an object like this:

```js
function main(input) {
  return {
    title: '',
    subtitle: '',
    image: '', // base64 data or SF Symbol name
  };
}
```

You can also return an array to provide multiple responses.

So essentially, the method's signature looks like this:

```ts
type Result =
  | string
  | { title: string; subtitle?: string; image?: string; };

declare function main(input: string): Promise<Result | Result[] | undefined>;
```

If the extension returns undefined, the input is passed to the next action.

You could also optionally provide a description and image using [JSDoc](https://jsdoc.app) comments:

```js
/**
 * Convert the input to uppercase.
 *
 * @image textformat
 */
function main(input) {
  return input.toUpperCase();
}
```

Intentify extracts them and displays them neatly in Spotlight.

Other valid tags are:

- `@displayName`: String. Provides a human-readable display name that differs from the file name. Enclose the name in double quotes if it contains spaces.
- `@showsDialog`: Boolean. Whether to display a dialog showing the result.
- `@avoidCopy`: Boolean. By default, non-empty results are copied to the system pasteboard. Enabling this option prevents that behavior.

See the [built-in examples](https://github.com/Intentify-app/Intentify/tree/main/IntentifyMac/Resources/Extensions) to learn more.

## Built-in APIs

### Intentify.askAI(prompt)

Used to communicate with [Foundation Models](https://developer.apple.com/documentation/FoundationModels).

```js
async function main(input) {
  return await Intentify.askAI(input);
}
```

### Intentify.renderUI(html, options)

Used to present a polished interface or prompt the user for input.

```js
async function main(input) {
  return await Intentify.renderUI(
    `
    <h1>Hello!</h1>
    <button onclick="Intentify.returnValue({ title: 'Hi!', image: 'hands.clap' })">Return Value</button>
    `,
    { title: 'What\'s up?', width: 480, height: 270 },
  );
}
```

Use `Intentify.returnValue` to continue execution with the specified `Result` described above.

### Intentify.listExtensions()

Used to list all available extensions.

```js
async function main(input) {
  const extensions = await Intentify.listExtensions();
  return JSON.stringify(extensions);
}
```

### Intentify.runExtension(name, input)

Used to run another extension with name and input.

```js
async function main() {
  return await Intentify.runExtension('Apple Colors', 'Red');
}
```

### Intentify.runService(name, input)

Used to run a [system service](https://support.apple.com/guide/mac-help/mchlp1012/mac) with input.

```js
async function main(input) {
  return await Intentify.runService('Make Sticky', 'Hello') // Returns a boolean
}
```

This allows you to run Shortcuts by enabling them in the services menu.

Check [Intentify.d.ts](https://github.com/Intentify-app/Intentify/blob/main/IntentifyMac/Resources/Intentify.d.ts) for type definitions.

## Bonus

Since Intentify uses the [App Intents](https://developer.apple.com/documentation/appintents) framework, it can also be used in [Shortcuts](https://support.apple.com/guide/shortcuts-mac/welcome/mac) and work with other actions nicely.

For example, you can pre-fill the first parameter to quickly run an extension within Spotlight:

<img width="862" alt="Shortcuts" src="https://github.com/user-attachments/assets/32f3a58b-02e9-49f2-9bdf-2a84a128bb04" />

You can also use Intentify as a handy JavaScript engine by leveraging the built-in `Eval JavaScript` extension:

<img width="862" alt="Eval JavaScript" src="https://github.com/user-attachments/assets/b01d43cc-e0b9-4046-a493-a3faedbe1ad6" />

> You might also want to check out this great tutorial: [How To Use Spotlight Actions In macOS Tahoe](https://www.youtube.com/watch?v=U8jcT25nX8U).

## Known Issues

- Sometimes, after invoking Intentify in Spotlight, the second text field is focused—this is a Spotlight bug.
- Sometimes, you must enter something into the second text field as the input—this is a Spotlight bug.
