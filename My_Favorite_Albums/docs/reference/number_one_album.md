# number_one_album

returns a list of the number one ranked album for each year between
start year and end year

## Usage

``` r
number_one_album(var.startyear, var.endyear)
```

## Arguments

- var.startyear:

  The starting year to include

- var.endyear:

  The last year to include

## Value

List of number one albums over given year band, including year, album,
and artist name

## Examples

``` r
number_one_album(2000, 2006)
#>   Year                                  Album              Artist
#> 1 2000 We Have the Facts and We're Voting Yes Death Cab for Cutie
#> 2 2001                   Yankee Hotel Foxtrot               Wilco
#> 3 2002                Lifted or the Story ...         Bright Eyes
#> 4 2003                       Transatlanticism Death Cab for Cutie
#> 5 2004                                Funeral         Arcade Fire
#> 6 2005                        The Sunset Tree  The Mountain Goats
#> 7 2006                         The Crane Wife    The Decemberists
number_one_album(1993, 1996)
#>   Year                             Album              Artist
#> 1 1993       August and Everything After      Counting Crows
#> 2 1994               Weezer (Blue Album)              Weezer
#> 3 1995 (What's the Story) Morning Glory?               Oasis
#> 4 1996        If You're Feeling Sinister Belle and Sebastian
```
