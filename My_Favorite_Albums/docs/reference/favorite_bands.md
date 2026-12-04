# Favorite Bands

Returns a ranking of bands with at least X rated albums. Allows for
inclusion of exclusion of EP's and Live Records

## Usage

``` r
favorite_bands(min_albums.var, live_ep.var)
```

## Arguments

- min_albums.var:

  The Minimum Amount of Albums Ranked for the artist.

- live_ep.var:

  Exclusion or Inclusion of EP's and Live Records

## Value

Return only artists with at least X rated albums

## Examples

``` r
favorite_bands(9, TRUE)
#>                Artist   Rating NumAlbums
#> 1    The Decemberists 9.000000        11
#> 2 Death Cab for Cutie 8.909091        11
#> 3 Belle and Sebastian 8.692308        13
#> 4           Radiohead 8.444444         9
#> 5       Damien Jurado 7.555556         9
#> 6      Mason Jennings 7.538462        13
#> 7               Wilco 7.307692        13
#> 8  The Mountain Goats 7.187500        16
favorite_bands(10, FALSE)
#>                Artist   Rating NumAlbums
#> 1    The Decemberists 8.916667        12
#> 2 Death Cab for Cutie 8.769231        13
#> 3 Belle and Sebastian 8.400000        25
#> 4           Radiohead 8.363636        11
#> 5      Mason Jennings 7.538462        13
#> 6               Wilco 7.307692        13
#> 7  The Mountain Goats 7.187500        16
```
