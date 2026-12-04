# missing_vinyl

Function that returns all albums that are not owned on vinyl that are
above the given rating

## Usage

``` r
missing_vinyl(missing_vinyl_rating.var)
```

## Arguments

- missing_vinyl_rating.var:

  The minimum rating the album must be to display

## Value

List of albums not owned on vinyl that are above the given rating.
Retuns the album artist and rating.

## Examples

``` r
missing_vinyl(10)
#>                                  Album     Artist Rating
#> 1 When I Was Born for the Seventh Time Cornershop     10
missing_vinyl(9)
#>                                  Album                     Artist Rating
#> 1 When I Was Born for the Seventh Time                 Cornershop     10
#> 2                   Irresistible Bliss              Soul Coughing      9
#> 3                The Forbidden Love EP        Death Cab for Cutie      9
#> 4                       Blueberry Boat         The Fiery Furnaces      9
#> 5           Scotland Yard Gospel Choir Scotland Yard Gospel Choir      9
#> 6                                Benji               Sun Kil Moon      9
```
