You can deploy private repositories. To do so, use the `sailer login` command. Please note that actually Gitub, Bitbucket and Gitlab are available. Gogs does not work. Github Cloud works with personal access tokens.

## Example

Let's use a self-hosted Gitlab instance.

My gitlab instance is: 'https://gitlab.example.net'.

Let's run `sailer login`.

I select the second option.

I set only the gitlab domain: 'gitlab.example.net'.

I give my username and my password.

Please note that Sailer asks for personal access token but you can use your password. It is not recommended because you password is stored into a text file.

Here is the screenshot resuming the login:

![Sailer login](https://s14.postimg.cc/yxajc6z29/Capture_d_e_cran_2018-04-19_a_11.42.27.png)

Then you can deploy private repositories with Sailer. Sailer will detect by itself if credentials are needed or not.

Please not that organizations are not supported at this time.