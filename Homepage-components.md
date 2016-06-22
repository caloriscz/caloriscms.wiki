Products on homepage:

``` code
<div class="container">
    {if $settings['store:enabled'] == 1}
        <div class="row">
            {foreach $store as $item}
                <div class="col-tn-12 col-xs-6 col-md-3">
                    {control product $item}
                </div>
            {/foreach}
        </div>
    {/if}
</div>
```

Events calendar

`<div class="calendar">`

`{control eventsCalendar}`
`</div>`

Newsletter:

`            <div class="newsletter">
                {control newsletterForm}
            </div>`

Carousel Box:

`<div class="container">
    {control carouselBox}
</div>`

Blog:

`<div class="blog">
    <h2><a n:href=":Front:Blog:default">Blog</a> 
    <a n:href=":Api:Blog:default" class="pull-right"><i class="fa fa-rss-square"></i></a>
    </h2>

    {control blogPreview}
</div>`