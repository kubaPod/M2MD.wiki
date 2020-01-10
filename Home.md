Welcome to the M2MD wiki, here is a quick start guide.


The paclet comes with a palette. It is outdated and the only available button there will convert a selected notebook to a MD string. The updates are coming.

More features were added in v0.2.0 though:

- `MDExport` utility: `MDExport["path/test.md", EvaluationNotebook[]]` exports markdown to `path/test.md` and associated images to `path/img/`

### Image export

Options `"ImagesExportURL"` and `"ImagesFetchURL"` control where images are saved and how are they linked to the MD file.

- `"ImagesExportURL"`

  - `Automatic` means `./img/`
  - `dir:(_String | _File)` means exactly there

- `"ImagesFetchURL"`

  - `Automatic` means the absolute path to exported images
  - `"Relative"` means `FileNameJoin[{FileNameTake[exportDir], "imageName.png"}]`
  - `_String | _File` means exactly in given dir
  - `URL[_]` means that the final image path will be created using `URLBuild` instead of `FileNameJoin`

The name of the image is a UUID unless the source cell contains `CellTags`, then the first tag is used as an image name.

Snippets with single images:

    M2MD[PreviousCell[],  "ImagesExportURL" -> Automatic] 

> \!\[image-76f31cc4-1dc6-4bc7-bbe8-0631e2681af6\]\(C:\Users\user\Documents\img\image-76f31cc4-1dc6-4bc7-bbe8-0631e2681af6.png\)

    M2MD[PreviousCell[], "ImagesExportURL" -> Automatic, "ImagesFetchURL" -> "Relative"]

> \!\[image-303bcb72-bb88-430f-9ba1-62ee0d928d33\]\(img\image-303bcb72-bb88-430f-9ba1-62ee0d928d33.png\)

    M2MD[PreviousCell[], "ImagesExportURL" -> Automatic, "ImagesFetchURL" -> URL["Test"]]  (*note the / *)
> \!\[image-822b8334-f5fd-43b2-8274-3a40165fe89c\]\(Test/image-822b8334-f5fd-43b2-8274-3a40165fe89c.png\)

    SetOptions[PreviousCell[], CellTags -> {"my-name"}];
    M2MD[PreviousCell[], "ImagesExportURL" -> $TemporaryDirectory, "ImagesFetchURL" -> URL@"online"]

> \!\[my-name\]\(online/my-name.png\)
