Thankful for [this tip!](https://community.spiceworks.com/topic/387016-how-do-i-find-newly-added-users-to-active-directory-with-powershell)!

`$When = ((Get-Date).AddDays(-30)).Date
Get-ADUser -Filter {whenCreated -ge $When} -Properties whenCreated`

or for groups:

`$When = ((Get-Date).AddDays(-30)).Date
Get-ADGroup -Filter {whenChanged -ge $When} -Properties whenChanged`


