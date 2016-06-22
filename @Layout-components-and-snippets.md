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