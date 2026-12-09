---
layout: doc
title: NuxtEditor
description: NuxtEditor field page for Windwalker Unicorn.
---

# NuxtEditor

`NuxtEditorField` provides a Notion like block editor built on Nuxt UI's `UEditor`, which runs on TipTap.
It adds a slash menu, a block menu with drag handles, tables with cell
colors, code blocks with a language selector, image upload by paste or
drop, and video embeds.

## Enabling the Field

Add `NuxtEditorField` to a form. The field renders a `<textarea>`, and
Unicorn JS mounts the editor next to it. The textarea holds the value
that the form submits, so the editor and the form stay in sync.

```php
use Unicorn\Field\NuxtEditorField;

$form->add('content', NuxtEditorField::class)
    ->label('Content');
```

The defaults need no extra options. The built-in [image upload](/documentation/unicorn/services/uploader/upload-service) also needs
an `image` profile in your configuration.

## Complete Example

The following article form stores HTML. It uploads images to the
`article` profile, and it adds a Rust entry to the code block languages.
The drag handle's block menu is hidden for this field:

```php
use Unicorn\Field\NuxtEditorField;
use Unicorn\Field\NuxtFieldOptions;

$form->add('content', NuxtEditorField::class)
    ->label('Content')
    ->format('html')
    ->enableImageUpload('article')
    ->configureOptions(
        function (NuxtFieldOptions $options) {
            $options->codeBlockLanguages = [
                ...NuxtFieldOptions::DEFAULT_CODE_BLOCK_LANGUAGES,
                'rust' => 'Rust',
            ];

            // A JavaScript option, not declared on NuxtFieldOptions.
            $options->toolbars = ['blockMenu' => false];

            return $options;
        }
    );
```

```php
// In the controller: the value is the HTML string.
$content = $app->input('content');
```

::: warning
The editor value is HTML written by users. The field does not sanitize
it. Sanitize the HTML before you render it on a public page.
:::

## Formats

`format()` sets the type of the stored value. The editor reads and
writes that type:

```php
// HTML (default): the value is an HTML string.
->format('html')

// Markdown: the value is a Markdown string.
->format('markdown')

// JSON: the value is the editor document, encoded as JSON.
->format('json')
```

::: warning
With the `json` format, invalid stored JSON opens an empty editor. The
next change in the editor replaces the stored value.
:::

## Image Uploads

Image upload is on by default. The field uses the built-in `file_upload`
route, with the profile `image`. The route requires a logged-in user, and
the profile must exist in `file_upload.profiles`. See
[Upload Service](/documentation/unicorn/services/uploader/upload-service).

Pass a string to `enableImageUpload()` to choose another profile. The
`uploadProfile()` value takes precedence over that string:

```php
// Built-in endpoint, profile "article".
->enableImageUpload('article')

// Built-in endpoint, the same profile set on its own.
->uploadProfile('article')

// Your own endpoint. Return the same JSON shape as the built-in upload.
->imageUploadUrl((string) $nav->to('article_image_upload'))

// No upload. The editor cannot insert uploaded images.
->enableImageUpload(false)
```

Pasted or dropped images from other hosts are not fetched by default. Set
`imageFetchUrl` to re-host them through an endpoint of your own. The
endpoint receives a POST with `url` and returns the same shape as the
upload endpoint. Hosts in `imageOwnHosts` are never fetched.

## Video and File Uploads

Video and file uploads are opt-in. `true` uses the built-in `file_upload` route with the `default` profile. A string selects another profile. An explicit URL overrides the built-in route.

```php
$form->add('content', NuxtEditorField::class)
    ->enableVideoUpload(true)
    ->enableFileUpload('attachment');

// Your own endpoints. Return the same JSON shape as the image upload.
$form->add('body', NuxtEditorField::class)
    ->videoUploadUrl((string) $nav->to('article_video_upload'))
    ->fileUploadUrl((string) $nav->to('article_file_upload'));
```

Each enabled kind adds a toolbar button and a slash-menu item. Pasted or dropped files are routed by mime type:

- `image/*`: an image node, which needs the image upload URL.
- `video/*`: a video embed node.
- Other types: a link whose text is the file name.

A kind that is not enabled is ignored on paste and drop. Uploaded files are inserted as plain links, with no file-card node.

## Table Class

Every table in the output gets the class `table table-bordered`. Change it with `tableClass`. An empty string removes the class.

```php
$form->add('content', NuxtEditorField::class)
    ->editorOptions(new NuxtFieldOptions(
        tableClass: 'table table-striped',
    ));
```

## Editor Options

`editorOptions()` passes options to the JavaScript editor. Options are
merged in this order, and the later value wins:

1. The field state, such as the format and the locale.
2. The application defaults in `NuxtEditorField::$defaultOptions`.
3. The values from `editorOptions()`.

Set the application defaults once, for example when the app boots:

```php
use Unicorn\Field\NuxtEditorField;
use Unicorn\Field\NuxtFieldOptions;

NuxtEditorField::$defaultOptions = new NuxtFieldOptions(
    captionFigure: true,
    tableColors: [
        'Primary' => 'var(--bs-primary)',
        'Warning' => 'var(--bs-warning)',
    ],
);
```

Use `configureOptions()` for logic that depends on the field. The callback
receives the merged `NuxtFieldOptions` and the field. It runs last, and it
must return the options:

```php
$form->add('content', NuxtEditorField::class)
    ->configureOptions(
        function (NuxtFieldOptions $options, NuxtEditorField $field) {
            $options->imageOwnHosts = ['cdn.example.com'];

            return $options;
        }
    );
```

List options, such as `codeBlockLanguages`, `tableColors`, and
`captionSyncAttrs`, replace the default list. They do not extend it. To
add to the built-in code block languages or table colors, start from the
`NuxtFieldOptions::DEFAULT_CODE_BLOCK_LANGUAGES` and
`NuxtFieldOptions::DEFAULT_TABLE_COLORS` constants.

### Height

The content area is `400px` high by default, and the content scrolls inside it. Set `height` to change that. A number is pixels, and a string is any CSS length.

```php
$form->add('content', NuxtEditorField::class)
    ->editorOptions(new NuxtFieldOptions(height: '50vh'));

// Grow with the content. `height` becomes the minimum height.
$form->add('body', NuxtEditorField::class)
    ->editorOptions(new NuxtFieldOptions(
        height: 300,
        autoHeight: true,
        maxHeight: 800,
    ));
```

`maxHeight` works only with `autoHeight`. Past that height, the content scrolls. Without `maxHeight`, the editor grows without a limit.

### Background Color

The toolbar and the content use the `--nuxt-editor-bg` CSS variable. It defaults to `#fff`. Set it on the editor host or on any parent element, for example in a dark theme:

```css
[data-bs-theme='dark'] {
  --nuxt-editor-bg: #212529;
}
```

### Toolbars

The `toolbars` key of `editorOptions()` hides or replaces a toolbar.
Pass `false` to hide one, or an array to replace its items:

```php
->editorOptions([
    'toolbars' => [
        'fixed' => false,
        'textBubble' => false,
    ],
])
```

Toolbar items contain functions, which PHP cannot send. From PHP, use
`false` or plain arrays only. To add or reorder items, use the JavaScript
API. See [Editors](/documentation/unicorn/javascript-frontend/ui/editors#nuxt-editor).

## Captions and Images

An image caption is saved in the `alt` and `title` attributes of the
image, which the default `captionSyncAttrs` sets. With the default
`captionFigure` of `false`, the HTML has no figure, and the frontend
renders the caption from those attributes. Set `captionFigure` to `true`
to output a `<figure>` with a `<figcaption>`:

```php
->editorOptions([
    'captionFigure' => true,
])
```

## Read-only Fields

A field that is `readonly()` or `disabled()` opens the editor read-only.
Users can read the content, but they cannot change it:

```php
$form->add('content', NuxtEditorField::class)
    ->readonly(true);
```

## Editor Events

The editor dispatches its events on the `<textarea>`. Listen to
`nuxt-editor:create` to reach the TipTap instance, and to `upload-start`,
`upload-success`, `upload-error`, and `upload-complete` to track uploads.
See [Editors](/documentation/unicorn/javascript-frontend/ui/editors#nuxt-editor)
for the JavaScript side.

## AI Completion

`NuxtEditorField` can show AI helpers: inline "continue writing" suggestions,
and an **Improve** menu on the selected text. The editor sends the text to a
server endpoint, and the endpoint calls an OpenAI compatible
`chat/completions` API. AI is off unless the environment enables it and the
field turns it on.

### Enabling

```php
use Unicorn\Field\NuxtEditorField;

$form->add('fulltext', NuxtEditorField::class)
    ->aiComplete(true);
```

- `true`: use the built-in `ai_complete` route, `POST /ai/complete`.
- A string: use your own URL. The endpoint must accept `prompt`, `mode`,
  and `language`, and return `{ "data": { "text": "..." } }`.

::: info
The field ignores `aiComplete` unless `UNICORN_AI_COMPLETE_ENABLED` is `1`.
The built-in route then returns 404.
:::

### Configuring the API

The default driver, `OpenAICompletion`, reads these environment variables:

| Variable | Default | Description |
|---|---|---|
| `UNICORN_AI_COMPLETE_ENABLED` | off | Must be `1` to enable AI. |
| `UNICORN_AI_COMPLETE_API_KEY` | required | API key. A missing key returns a 500 error. |
| `UNICORN_AI_COMPLETE_API_BASE` | `https://api.openai.com/v1` | Base URL of any OpenAI compatible API. |
| `UNICORN_AI_COMPLETE_MODEL` | `gpt-6-luna` | Model name. |
| `UNICORN_AI_COMPLETE_REASONING_EFFORT` | `none` | Reasoning effort. |

::: tip
Keep `UNICORN_AI_COMPLETE_REASONING_EFFORT` at `none`. With a reasoning
model, the small token budget can run out while the model thinks, and the
result is an empty string.
:::

API errors and empty results are written to the `unicorn/ai` log channel.

### Customizing the Improve Menu

Use `aiActions()` to choose the actions and their order. An entry is an
action name, an `'action' => 'Label'` pair, or an array with `action`,
`label`, and `icon`. Unknown names are ignored. The available actions are
`fix`, `extend`, `reduce`, `simplify`, `continue`, `summarize`, and
`translate`.

```php
use Unicorn\Field\NuxtEditorField;
use Unicorn\Field\NuxtFieldOptions;

$form->add('fulltext', NuxtEditorField::class)
    ->aiComplete(true)
    ->aiActions([
        'fix',
        'extend' => 'Make it longer',
        [
            'action' => 'reduce',
            'label' => 'Shorter',
            'icon' => 'fas fa-scissors',
        ],
        'translate',
    ])
    ->editorOptions(new NuxtFieldOptions(
        aiLanguages: ['English', '正體中文'],
    ));
```

- Labels default to the `unicorn.nuxt.editor.action.ai.*` language keys.
  A custom label is used as it is, so translate it yourself.
- `aiLanguages` is set in `editorOptions()`. It sets the languages of the
  Translate sub-menu. The default is English, 繁體中文, and 日本語. A list
  replaces the default. An empty list hides Translate.

### Adding an AI Action

`addAiAction()` adds an action or replaces one of the built-in actions. It
takes the action name, an optional label, and an optional icon:

```php
use Unicorn\Field\NuxtEditorField;
use Unicorn\Field\NuxtFieldOptions;

$form->add('fulltext', NuxtEditorField::class)
    ->aiComplete(true)
    ->addAiAction(action: 'fix', label: 'Fix it', icon: 'fas fa-wrench')
    ->editorOptions(new NuxtFieldOptions(
        extraStylesheets: [
            'https://cdnjs.cloudflare.com/ajax/libs/font-awesome/'
                . '6.5.0/css/all.min.css',
        ],
    ));
```

The `icon` value is a string of CSS classes, rendered as an `<i>` element.
Load the stylesheet that defines the classes with `extraStylesheets`.
Iconify names are not supported.

To change the built-in actions for every field, override the protected
`$aiActions` property in a subclass of `NuxtEditorField`. A call to
`aiActions()` replaces the whole built-in list.

### Styles and Icon Fonts

The editor renders in a shadow root, so page CSS does not reach it. Use
`extraStyles` for CSS text and `extraStylesheets` for stylesheet URLs. Both
are injected into the editor. `@font-face` rules are hoisted to the document
automatically.

```php
use Unicorn\Field\NuxtEditorField;
use Unicorn\Field\NuxtFieldOptions;

$form->add('fulltext', NuxtEditorField::class)
    ->editorOptions(new NuxtFieldOptions(
        extraStyles: [
            '@font-face {
                font-family: "MyIcons";
                src: url("/fonts/my-icons.woff2") format("woff2");
            }',
        ],
    ));
```

### Customizing the Driver

The controller depends on `AiCompletionDriverInterface`. `UnicornPackage`
binds `OpenAICompletion` to it. To use another provider, bind your own
implementation to the interface:

```php
interface AiCompletionDriverInterface
{
    public function complete(
        string $prompt,
        string $mode = 'continue',
        string $language = '',
    ): string;

    public function stream(
        string $prompt,
        callable $onChunk,
        string $mode = 'continue',
        string $language = '',
    ): void;

    public function validateMode(string $mode): void;
}
```

To change the prompts and keep `OpenAICompletion`, add modes. Instructions
can be a string or a closure that receives the target language:

```php
use Unicorn\Module\Ai\OpenAICompletion;

$driver = $container->get(OpenAICompletion::class);

$driver->addMode(
    'formal',
    'Rewrite the text in a formal tone. Only output the result.',
    maxTokens: 500,
)->addMode(
    'translate',
    fn (string $language) => "Translate to {$language}.",
);
```

`addMode()` replaces a built-in mode with the same name. To turn off
built-in modes, call `disableBuiltInModes()`:

```php
$driver->disableBuiltInModes();
$driver->disableBuiltInModes(['extend', 'reduce']);
```

Custom modes are not affected. A request for a disabled mode returns a 400
error.

### Limits

- The prompt must not be empty. It is limited to 10000 characters, and a
  longer prompt returns a 413 error.
- The `continue` mode returns at most 40 tokens of plain text. The other
  built-in modes return up to 500 tokens and keep markdown.

### Streaming

`POST /ai/complete` streams its response as `application/x-ndjson`, one JSON
object per line:

```text
{"text":"chunk"}
{"error":"message"}
```

An error that happens after streaming starts arrives as an `error` line.
Validation errors, such as a missing login or an unknown mode, return a
normal JSON error before streaming starts. A custom driver must implement
`stream()` and `validateMode()`. With Nginx, buffering is already turned off
by the `X-Accel-Buffering` header.

## Inserting Content from JavaScript

`useNuxtEditor()` returns a controller that writes into the editor from
outside code. Wait for the promise, then call its methods:

```ts
import { useNuxtEditor } from '@windwalker-io/unicorn-next';

const editor = await useNuxtEditor('#input-item-fulltext');

editor.insert('# Title\n\nParagraph **bold**', {
  format: 'markdown',
  position: 'replace-all',
});

editor.getSelection(); // The selected plain text.
editor.focus();
```

- `format`: `markdown` (default), `html`, or `text`.
- `position`: `cursor`, `start`, `end`, `replace-selection` (default), or
  `replace-all`.

## Extending the Editor from JavaScript

The `extensions` and `handlers` options of `u.nuxtEditor()` customize the internal TipTap editor. They are JavaScript-only, and `NuxtFieldOptions` has no matching key.

```js
u.nuxtEditor('#editor', {
  // Array: appended to the defaults.
  // Function: receives the defaults and returns the final list.
  extensions: (defaults, { tiptap }) => [
    ...defaults,
    MyNode(tiptap),
  ],

  // Object: merged over the built-in handlers.
  // Function: receives the defaults and returns the final map.
  handlers: {
    myAction: {
      canExecute: () => true,
      execute: (editor) => ({ run: () => true }),
      isActive: () => false,
    },
  },
});
```

The context also has `options`, `uploadImage`, `uploadVideo`, and `uploadFile`. `context.tiptap` exposes `Node`, `Extension`, `mergeAttributes`, `Plugin`, `PluginKey`, `Decoration`, and `DecorationSet`. Use these instead of bundling a second copy of TipTap, which would break the schema identity. Reference a handler from toolbar, slash, or block-menu items by its `kind`.

## Option Reference

`NuxtFieldOptions` declares these keys. Set them with `configureOptions()`,
in `NuxtEditorField::$defaultOptions`, or as array keys of `editorOptions()`:

- `format`: `html`, `markdown`, or `json`. Use `format()` on the field.
- `locale`: the editor language. The field sets it from the application locale.
- `readonly`: opens the editor read-only.
- `imageUploadUrl`: the endpoint for pasted and dropped images. The field sets
  it from `enableImageUpload()`.
- `height`: the content area height. A number is pixels. Defaults to `400px`.
- `autoHeight`: grow with the content. `height` is then the minimum.
- `maxHeight`: with `autoHeight`, the height where scrolling starts.
- `videoUploadUrl`, `fileUploadUrl`: the endpoints for video and file
  uploads. The field sets them from `enableVideoUpload()` and
  `enableFileUpload()`.
- `tableClass`: the class set on every table.
- `props`: extra props passed to the Nuxt UI `UEditor` component.
- `unicorn`: internal settings. The field sets `stack_name` from `stackName()`,
  so change the name there.
- `captionSyncAttrs`: image attributes that mirror the caption, such as `alt`
  and `title`. The field sets `alt` and `title`. A list, replaced as a whole.
- `captionFigure`: when `true`, the output renders a caption as a `<figure>`.
  The field sets `false`.
- `imageFetchUrl`: an endpoint that downloads a remote image and stores it.
- `imageOwnHosts`: hosts that are not fetched. Empty means the current host.
  A list, replaced as a whole.
- `codeBlockLanguages`: the language selector values and labels. Replaced as a
  whole. Start from `NuxtFieldOptions::DEFAULT_CODE_BLOCK_LANGUAGES` to extend.
- `codeBlockAliases`: a map of aliases to languages. Empty means
  `DEFAULT_CODE_BLOCK_ALIASES`.
- `tableColors`: the palette for table cell colors. Replaced as a whole. Start
  from `NuxtFieldOptions::DEFAULT_TABLE_COLORS` to extend.

Other keys, such as `toolbars`, pass to the JavaScript editor unchanged. See
[Toolbars](#toolbars).

## Options Reference

The table lists the methods specific to the Nuxt editor field.

| Method | Description | Default |
|--------|-------------|---------|
| `enableImageUpload()` | Enable image upload, or pass a profile name. | `true` |
| `getEnableImageUpload()` | Return the image upload setting. | `null` |
| `imageUploadUrl()` | Set a custom image upload URL. | Built-in `image` URL |
| `getImageUploadUrl()` | Return the upload URL for a profile. | Built-in `image` URL |
| `stackName()` | Set the loading stack name used during uploads. | `uploading` |
| `getStackName()` | Return the loading stack name. | `null` |
| `toolbar()` | Set the toolbars of the editor. Passed to `toolbars`. | — |
| `getToolbar()` | Return the toolbar setting. | `null` |
| `format()` | Set the content format, such as `html`. | `html` |
| `getFormat()` | Return the content format. | `null` |
| `configureOptions()` | Set a callback that adjusts the editor options. | `null` |

[Common form field methods](/documentation/components/form/fields) such as `label()`, `required()`, and `disabled()` also work.

See:
- [Blocking Save During Uploads](/documentation/unicorn/mvc-crud/css-js-in-mvc-pages#blocking-save-during-uploads)
- [SimpleStack](/documentation/unicorn/javascript-frontend/ui/simple-stack)

## Related

- [TinyMCE Editor](./tinymce-editor)
- [Editors](/documentation/unicorn/javascript-frontend/ui/editors)
- [Upload Service](/documentation/unicorn/services/uploader/upload-service)
- [Form Utilities](/documentation/unicorn/form-fields/form-utilities)

