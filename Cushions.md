Crafted from **Wool** or **Fabrics** and some **String** around a squishy core of **Hay** or a **Bundle of Feathers**, these slab-like blocks will reduce fall damage depending on how high they are stacked.

## Using Cushions
- **Cushions** are available in the sixteen standard colors, plus a "plain" variant.
- **Plain Cushions** can be crafted from **Plain Fabric**.
- **White Cushions** can be crafted from **White Fabric** or **White Wool**.
- **White Cushions** can be dyed into all the other varieties (except **Plain**).
- **Cushions** can also be crafted directly from colored **Wool** or **Fabric**.
- When encountering a flowing fluid, **Cushions** will be washed away.
- An entity falling upon a **Cushion** will experience reduced fall damage depending on how high the cushions are stacked.

## For Example...
![](images/example-cushions.png)

Depited: An assortment of **Cushions**.

## Cushion Stack Explanation
The way cushions in a stack reduce fall damage bears some further explanation:
- By default, each **Cushion** in an uninterrupted vertical stack will reduce effective fall distance by 20%. This is multiplicative, so a stack of 3 cushions will reduce the fall damage by about half. The precise formula used for fall reduction is `(EffectiveDistance) = (RealDistance) * (1.0 - (Reduction))^(CushionQuantity)`.
- If there is *any* gap, full block or otherwise, in the vertical stack of **Cushions**, the remaining **Cushions** below will not be counted. The number of full block spaces examined below the initially landed-upon block is four by default, but this value can be changed by configuration.
- The axial orientation of the **Cushion** does not matter if there are two occupying the same block space, but if there is only one, whether or not it is counted for fall reduction depends on whether any side of it is flush with the block above.

An illustrative example follows:

![](images/example-cushions-fall.png)

Assuming that an entity falls upon the topmost block in these three columns of cushions:
- The leftmost column has **5** **Cushions** that will count towards fall reduction
- The middle column has **4** **Cushions** that will count towards fall reduction
- The rightmost column has **5** **Cushions** that will count towards fall reduction
- In each column, the **Green Cushions** count as two, the **Yellow Cushions** count as one, and the **Red Cushions** are not considered.
