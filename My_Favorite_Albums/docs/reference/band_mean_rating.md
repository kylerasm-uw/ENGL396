# band_mean_rating

calculates the average rating of all ranked albums by a given artist or
band

## Usage

``` r
band_mean_rating(band.var)
```

## Arguments

- band.var:

  The name of the band or artist

## Value

average rating rounded to 2 decimal places

## Examples

``` r
band_mean_rating("Kitty Craft")
#> [1] "Average Rating: NaN"
band_mean_rating("Broadcast")
#> [1] "Average Rating: 6.00"
```
