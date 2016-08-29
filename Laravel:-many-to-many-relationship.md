As you can see in Laravel document: [https://laravel.com/docs/5.3/eloquent-relationships#many-to-many](https://laravel.com/docs/5.3/eloquent-relationships#many-to-many), we have enough document for Many to Many relationship. 
And, in my project, I apply for: Product and Category[Nested Category], Post and Tag.
But, the most difficult thing spend my time is how to edit the Products, with many checkbox for Category. I try to find how to apply HTMLCollective for this case, but no result. 

Here is my Solution.

## Product vs Category
Product:

`class Product extends Model`
`{`
    `public function categories() {`
        `return $this->belongsToMany('App\Category', 'products_categories'); //product_id category_id`
    `}`
`}`

Category: 

`class Category extends Model implements ModelInterface, SluggableInterface`
`{`
    `use SluggableTrait;`

    `public $table = 'categories';`
    `public $timestamps = false;`
    `protected $fillable = ['title'];`
    `protected $appends = ['url'];`

    `protected $sluggable = array(`
        `'build_from' => 'title',`
        `'save_to' => 'slug',`
    `);`

    `public function articles()`
    `{`
        `return $this->hasMany('Fully\Models\Article');`
    `}`

    `public function setUrlAttribute($value)`
    `{`
        `$this->attributes['url'] = $value;`
    `}`

    `public function getUrlAttribute()`
    `{`
        `return 'category/'.$this->attributes['slug'];`
    `}`
`}`

_** That is nested category _

## ProductController > Edit
`$curCategory = $product->categories;`

## Product > edit.blade.php
`@foreach($categories as $node)`
`<div class="form-group">    `
    `<div class="col-sm-9">  `
        `@if ($curCategory->contains('id', $node->id))  `
            `{!! Form::checkbox($node->id, $node->id, true) !!}`
        `@else`
            `{!! Form::checkbox($node->id, $node->id, null) !!}`
        `@endif`
        `{!! Form::label($node->id, $node->name, ['class' => 'control-label']) !!}`
    `</div>`
`</div>`
`@endforeach`
