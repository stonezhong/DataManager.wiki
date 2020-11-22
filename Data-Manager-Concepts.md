* [dataset](#dataset)

# dataset
The same as what [wiki's definition](https://en.wikipedia.org/wiki/Data_set), however, our dataset has extra attributes:
* major version and minor version. It will be easier to show some examples:
> asset1 and asset2 belongs to the same dataset, same major version and minor version, the should have exactly the same schema
> asset1 and asset2 belongs to the same dataset, same major version and different minor version, the asset with the higher minor version's schema should be backward compatible to the assert of a lower minor version
> asset1 and asset2 belongs to the same dataset, different major version, they could have totally unrelated, incompatible schemas.


