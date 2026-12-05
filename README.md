<img src="assets/logo.png" width="112" height="112" alt="A golden masked weaver grips a green reed in its bill.">

# Blyx Weaver

Lay out equal-width tiles on small or large viewports, distribute leftover pixels and map pointer coordinates back to an item.

A grid can draw a tile in one place and dispatch a click to its neighbor if painting and input code round dimensions differently. CSS Grid describes how tracks and gaps form a layout. Weaver uses one integer track calculation for both drawing and input. [W3C, CSS Grid Layout Module Level 1](https://www.w3.org/TR/css-grid-1/#grid-tracks)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-weaver](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-weaver.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-weaver)

## Editor extension

Install **RahulChaube.blyx-weaver** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-weaver-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/weaver#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-weaver-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-weaver-starter-0.1.0.zip)

## Install and run

Install the Blyx 0.2.1 compiler and a Rust toolchain with a host linker. Clone the versioned release, then run its small example and regression suite.

```sh
cargo install --locked --version 0.2.1 blyxc
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-weaver.git
cd blyx-weaver
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

Expected output from the small example

```text
3
112
1
```

## Render a file chooser as SVG

The example draws five file tiles in three columns. The final row has two items. Use the same geometry for touch or mouse hit testing when embedding the layout in a UI host.

```sh
blyxc native-run project.blyx
```

Run `blyxc native-run project.blyx > chooser.svg` and open the result in a browser. Your application supplies the window, painting and input events.

View the generated [chooser.svg](https://www.blyx-lang.space/framework-examples/chooser.svg).

[Run the portable example in the browser](https://www.blyx-lang.space/play?example=package-weaver) · [Follow the handbook exercise](https://doc.blyx-lang.space/guide/weaver) · [Download the release](https://github.com/Rahulchaube1/blyx-weaver/releases/tag/v0.1.0)

## Use the framework in your own project

From the folder containing your entry file, clone the release into `vendor/weaver`.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-weaver.git vendor/weaver
```

```blyx
use vendor::weaver::weaver;

fn main() {
    let columns = we_columns(320, 8, 8, 80, 6);
    let second = we_rect(320, 8, 8, columns, 48, 1);
    println!(columns);
    println!(at(second, 0));
    println!(we_hit(320, 8, 8, columns, 48, 5, 113, 19));
}
```

Run `blyxc native-run main.blyx`.

Use integer logical pixels. Width, inset, gap, minimum width and row height support values up to 1,000,000. The column limit is 1–10,000, and a grid can address 1,000,000 items. Invalid geometry produces an empty rectangle or a missed hit. Right and bottom edges are exclusive. A narrow positive content area uses one column.

| API | Behavior |
| --- | --- |
| `we_columns(width, inset, gap, minimum, limit)` | Choose a responsive column count; zero indicates an empty or invalid content area. |
| `we_rect(width, inset, gap, columns, rowHeight, index)` | Return [x, y, width, height] in logical pixels. |
| `we_hit(width, inset, gap, columns, rowHeight, count, x, y)` | Find the item under a pointer. Gutters, empty cells and outside positions return −1. |

## Contribute

When opening an issue, include the smallest reproducing Blyx input, the compiler version and the output you expected. [Source and issues](https://github.com/Rahulchaube1/blyx-weaver/issues) · [Blyx community](https://www.blyx-lang.space/community)

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/weaver/verify_install.blyx
```

On success it prints `weaver: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 8 checks from your own Blyx test program, import `vendor::weaver::verification` and call `weaver_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `weaver_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::weaver::batch` and call `weaver_batch_record(row)` to apply `we_rect` to one tab-separated record. The columns, in order, are `width`, `inset`, `gap`, `cols`, `row_height`, `index`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/weaver/batch_cli.blyx -- vendor/weaver/batch_sample.tsv` from the extracted Nest package. The first line must match `weaver_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `width, inset, gap, cols, row_height, index`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `weaver_bind_columns(header)` once and pass the result to `weaver_bound_record(binding, row)` from `vendor::weaver::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/weaver/batch_cli.blyx -- vendor/weaver/window_sample.tsv` to try a reordered export.

[Native demo, downloads and TSV file input](CLI.md)

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
