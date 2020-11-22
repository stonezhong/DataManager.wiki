* [dataset](#dataset)
* [asset](#asset)

# dataset
The same as what [wiki's definition](https://en.wikipedia.org/wiki/Data_set), however, our dataset has extra attributes:
* major version and minor version. It will be easier to show some examples:
> asset1 and asset2 belongs to the same dataset, same major version and minor version, the should have exactly the same schema
> asset1 and asset2 belongs to the same dataset, same major version and different minor version, the asset with the higher minor version's schema should be backward compatible to the assert of a lower minor version
> asset1 and asset2 belongs to the same dataset, different major version, they could have totally unrelated, incompatible schemas.


# asset
Any asset belongs to a dataset. 

* asset is immutable. You cannot change the content of an asset.
* Within a dataset, asset is uniquely identified by path and revision
    * We usually uses <code>asset path</code> to represent an asset, for example, <code>tradings:1.0:1:/foo/bar</code> is an asset path, it represent an asset belongs to dataset <code>tradings</code>, where <code>major vesion</code> is 1.0 and <code>minor version</code> is 1, and the asset path is <code>/foo/bar.parquet</code>
* asset has revision. It allows user to fix an asset by re-publish it, when doing so, it automatically bumps the revision, and put the old asset in "deleted" status.
