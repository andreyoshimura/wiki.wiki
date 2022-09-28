`Import-Module activedirectory
Get-ADUser -Properties * -Filter * | ?{$_.LastLogonDate -lt (Get-Date).adddays(-90)}|%{$_.SamAccountName}`

* Contas sem autenticar a mais de 90 dias
`Get-ADUser -Filter {Enabled -eq $true -and PasswordNeverExpires -eq $true}`

