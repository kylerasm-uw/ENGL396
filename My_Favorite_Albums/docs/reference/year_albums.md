# year_albums

returns the top ranked albums for a given year

## Usage

``` r
year_albums(year.var)
```

## Arguments

- year.var:

  The year to return the albums for

## Value

Data frame containing album ranking, album name, and artist sorted by
ranking

## Details

List the top albums for a year, in ranking order

## Examples

``` r
year_albums(1998)
#>    Ranking                           Album                Artist
#> 1        1     The Boy With the Arab Strap   Belle and Sebastian
#> 2        2                              XO         Elliott Smith
#> 3        3                         Peloton          The Delgados
#> 4        4       Something About Airplanes   Death Cab for Cutie
#> 5        5                  Mason Jennings        Mason Jennings
#> 6        6 This is Just a Modern Rock Song   Belle and Sebastian
#> 7        7                              Up                   REM
#> 8        8   In the Aeroplane Over the Sea    Neutral Milk Hotel
#> 9        9                Deserter's Songs           Mercury Rev
#> 10      10        Mermaid Avenue, Volume I Billy Bragg and Wilco
#> 11      11     Car Wheels on a Gravel Road      Lucinda Williams
#> 12      12                This is Hardcore                  Pulp
#> 13      13    Before These Crowded Streets    Dave Matthews Band
#> 14      14                  The Masterplan                 Oasis
#> 15      15      Airbag / How Am I Driving?             Radiohead
#> 16      16                     Moon Safari                   Air
#> 17      17                     Out of Tune              Mojave 3
#> 18      18          Feeling Strangely Fine             Semisonic
#> 19      19     The Salesman and Bernadette          Vic Chestnut
#> 20      20 How It Feels to Be Something On Sunny Day Real Estate
#> 21      21                  American Water           Silver Jews
#> 22      22                     Bring It On                 Gomez
#> 23      23       Its Hard to Find a Friend        Pedro the Lion
#> 24      24       No One's Really Beautiful                  Jude
#> 25      25                     Version 2.0               Garbage
#> 26      26                 Featuring Birds                 Quasi
#> 27      27                             TNT              Tortoise
#> 28      28                Americana Deluxe  Big Bad Voodoo Daddy
#> 29      29              Practical Footwear            Sodastream
#> 30      30             Electro-Shock Blues                  Eels
#> 31      31                   The Three EPs         The Beta Band
#> 32      32                    Into the Sun           Sean Lennon
#> 33      33     You've Come a Long Way Baby           Fatboy Slim
#> 34      34                    White Ladder            David Gray
#> 35      35            Prolonging the Magic                  Cake
#> 36      36      All the Pain Money Can Buy              Fastball
year_albums(2026)
#> [1] Ranking Album   Artist 
#> <0 rows> (or 0-length row.names)
```
