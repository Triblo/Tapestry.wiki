# WhereLikeIn():
## How to make your own macro
If you want a whereLikeIn function you can use across your app like Laravel's whereIn() or whereLike() if they got together and made something like a perfect little mix of efficiency, don't stress! You can do this!

### Creating your new whereLikeIn() macro
First, you'll need to add something like this in the boot method of one of your **registered** service providers, such as AppServiceProvider.php. 

```bash
// Macro to search single/multiple columns with single/multiple search terms
Builder::macro('whereLikeIn', function ($columns, $searchTerms) {
    $this->where(function (Builder $query) use ($columns, $searchTerms) {
        foreach (Arr::wrap($columns) as $column) {
            $query->orWhere(function ($query) use ($column, $searchTerms) {
                foreach ($searchTerms as $searchTerm) {
                    $query->where($column, 'LIKE', $searchTerm);
                }
            });
        }
    });
    return $this;
});
```

### Using your new whereLikeIn() macro
Here's an example of how to use your new macro. Here I'm using it in a local scope to sort through both the "name" and "description" columns of a product model using multiple search terms.

```bash
    /**
     * Filter products by name/description keywords
     *
     * @return Illuminate/Database/Eloquent/Builder
     */
    public function scopeHasKeywordsLike(Builder $builder, string $keywords)
    {
        // Separate the keywords into array
        $wordArray = explode(" ", $keywords);

        // Append % % to each word to search anywhere in the string
        $likeWords = array_map(function ($word) {
            return '%' . $word . '%';
        }, $wordArray);

        // Return builder that is checking name/description like all the keywords
        return $builder->whereLikeIn(['name', 'description'], $likeWords);
    }
```

### Examples
Now that we have our new **whereLikeIn** macro in place, here's what it looks like in action.
Let's say that we pass it a couple of search terms like `Hex screw`. These are the names/descriptions of the products returned:
```json
{
    {
          "name": "9405 Box Newel Kit",
          "description": "9405 4 3\/4\" Box Newel Mounting Kit, 7\" tall x 3 1\/8\" square (P\/N 388590), includes 3\/8\"-7 x 8\" Grade A Zinc Finish Hex Head Lag Screw (P\/N 157947) and 3\/8\" Flat Washer (P\/N 251677)"
        },
        {
          "name": "3\/8\"-7 x 8\" Grade A Zinc Finish Hex Head Lag Screw",
          "description": ""
        },
        {
          "name": "5\/16\"-18 x 5\/8\" Grade 18-8 Stainless Steel Hex Cap Screw",
          "description": null
        },
        {
          "name": "3\/8\"-7 x 6\" Grade 18-8 Stainless Steel Hex Head Lag Screw",
          "description": null
        },
        {
          "name": "5\/16\"-18 x 1\" Hex Drive Set Screw",
          "description": "5\/16\"-18 x 1\" Hex Drive Cup Point Grade 316 Stainless Steel Socket Set Screw"
        },
        {
          "name": "3\/8\"-7 x 4\" Hex Head Lag Screw 18-8 Stainless",
          "description": "3\/8\"-7 x 4\" Hex Head Lag Screw 18-8 Stainless"
        },
        {
          "name": "1\/2\"-6 x 2\" Zinc Finish HHLS",
          "description": "1\/2\"-6 x 2\" Grade A Zinc Finish Hex Lag Screw"
        },
}
```
Then I remember that I actually want to search for `stainless` only, so I change my search keywords to `stainless hex screw`. Which filters out the chaff and gives me just the products with these names/descriptions:
```json
{
    {
        "name": "5\/16\"-18 x 5\/8\" Grade 18-8 Stainless Steel Hex Cap Screw",
        "description": null
    },
    {
        "name": "3\/8\"-7 x 6\" Grade 18-8 Stainless Steel Hex Head Lag Screw",
        "description": null
    },
    {
        "name": "5\/16\"-18 x 1\" Hex Drive Set Screw",
        "description": "5\/16\"-18 x 1\" Hex Drive Cup Point Grade 316 Stainless Steel Socket Set Screw"
    },
    {
        "name": "3\/8\"-7 x 4\" Hex Head Lag Screw 18-8 Stainless",
        "description": "3\/8\"-7 x 4\" Hex Head Lag Screw 18-8 Stainless"
    },
}
```
Aaah, yes. That's better. And that's how it's done! Enjoy your new whereLikeIn macro!


### TLDR;
Create a macro that loops through columns and search term strings on a Database Eloquent Builder, and put it in a registered service provider.