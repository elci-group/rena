# rena

A Rust command-line utility for planning and applying file renames. Use a deterministic schema for routine changes, or optionally ask Gemini for filename suggestions.

## Quick start

From the repository root:

~~~sh
cargo build --locked
cargo run --locked -- --help
cargo run --locked -- ./sample-files -s '{orig}_{date}.{ext}'
~~~

The last command previews planned renames. Test on a small directory first: directory targets are walked recursively by the current planner. Review the plan before adding `--apply`, which changes files on disk.

## Optional Gemini modes

- `--contextual` sends filenames to the model for consistent naming.
- `--expressive` sends text excerpts from files to the model for content-based suggestions.

Both require `GOOGLE_API_KEY`. Don't use these modes on confidential material. The schema mode does not require a model key. `--listen` is a placeholder.

Run `cargo test --locked` for the local test suite. The [CLI](src/main.rs), [planner](src/planner.rs) and [schema implementation](src/schema.rs) define the current behaviour.
