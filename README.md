# rcbump

`rcbump` is the successor to [rchook](https://github.com/musictheory/rchook). It is intended for single-repository projects and has a simpler implementation.

In response to a Product->Archive in Xcode, automatically:

 1. Verify git working directory is clean
 2. Bump build number to next even number
 3. Do a `git commit` / `git tag`
 4. Bump build number to next odd number, do another `git commit`


## Xcode Scripts

Setting up Xcode is similar to [rchook](https://github.com/musictheory/rchook#xcode-scripts), but no "Build -> Pre-actions" phase is required.

In the "Build Phases" tab for your main target, add a "Run Script Phase" with the following content:

```sh
which rcbump

if [ $? -eq 0 ]; then
    rcbump build
    exit $?
fi
```

In the "Edit Scheme" window for the project, add an "Archive -> Post-actions" script:

```
which rcbump && rcbump post
```

The `build` and `post` do not take any arguments. Unlike `rchook`, `rcbump` does not handle code-signing, zipping, or uploading.

# License

Public Domain
