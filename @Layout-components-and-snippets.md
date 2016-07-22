User login:

```
<ul class="nav navbar-nav navbar-right">
                    {if $user->loggedIn}
                        <li><a n:href=":Front:Profile:default"><strong>{$member->username}</strong></a></li>
                        <li><a n:href=":Front:Sign:out"><i class="fa fa-sign-out"></i></a></li>
                    {else}
                        <li><a n:href=":Front:Profile:default"><strong>{_dictionary.main.LoggingIn}</strong></a></li>
                        <li><a n:href=":Front:Sign:up">{_dictionary.main.SignUp}</a></li>
                    {/if}
</ul>
```

Language Box:

```
<div class="lang-box">
                <ul class="nav nav-pills navbar-right">
                    <li{if $langSelected == 'cs'} class="active"{/if}>
                        <a n:href="this, locale => cs, (expand) $args">cs</a></li>
                    <li{if $langSelected == 'en'} class="active"{/if}>
                        <a n:href="this, locale => en, (expand) $args">en</a></li>
                </ul>
</div>
```

Cart row:

```
    <div class="container">
        <div class="navbar yamm">
            <div class="col-md-6 text-left">
                {control search}
            </div>
            <div class="col-md-6" style="padding-left: 0;">
                <ul class="nav navbar-nav navbar-right" style="padding: 0;">
                    <li class="dropdown">
                        {control cartBox}
                        <ul class="dropdown-menu" style="padding: 0;">
                            <li style="padding: 0;">
                                <div class="yamm-content">
                                    <i class="fa fa-cart"></i>
                                    {control cartList 'mini'}
                                </div>
                            </li>
                        </ul>
                    </li>
                </ul>
            </div>
        </div>
    </div>
```

Top navigation menu:

```
    <div class="container">
        <nav class="navbar navbar-default top-nav navbar-0-space">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle collapsed" data-toggle="collapse"
                        data-target="#bs-example-navbar-collapse-1" aria-expanded="false">
                    menu <i class="fa fa-bars"></i>
                </button>
            </div>
            <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
                {control navbarMenu, 1}
            </div>
        </nav>
</div>
```

Facebook social:

```
{control socialFacebook, 'share'}
```

Social networks: Facebook

You can choose page, like or share as a parameter

```
{control socialFacebook, 'parameter'}
```