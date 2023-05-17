
# WhereLikeIn():
## How to make your own whereLikeIn macro to use across your app since Laravel (currently) doesn't have one.

### TLDR;
Create a macro that loops through columns, then search term strings and put it in a registered service provider.

### Explaination: Creating your new whereLikeIn() macro
If you want a whereLikeIn function you can use in any Eloquent Query Builder like Laravel's whereIn() or whereLike(), don't stress!
You'll need to add something like this in the boot method of one of your *registered* service providers, such as AppServiceProvider.php.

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
Then anywhere you're using Builder, you can use it!

### Examples: Using your new whereLikeIn() macro
Here's an example of how I'm using it in a keywords search, in both the "name" and "description" columns of a product model.

```bash
    /**
     * Filter products by name/description keywords
     *
     * @return Builder
     */
    public function scopeHasKeywordsLike(Builder $builder, string $keywords)
    {
        //Separate words in the string into array
        $wordArray = explode(" ", $keywords);

        //Append % % to each word to search anywhere in the string
        $likeWords = array_map(function ($word) {
            return '%' . $word . '%';
        }, $wordArray);

        //Return builder that is checking name/description like all the keywords
        return $builder->whereLikeIn(['name', 'description'], $likeWords);
    }
```