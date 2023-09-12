`Import-Module activedirectory
Get-ADUser -Properties * -Filter * | ?{$_.LastLogonDate -lt (Get-Date).adddays(-90)}|%{$_.SamAccountName}`

## Contas sem autenticar a mais de 90 dias

`Get-ADUser -Filter {Enabled -eq $true -and PasswordNeverExpires -eq $true}`

`Get-ADUser -Filter {LastLogonTimeStamp -lt (Get-Date).Adddays(-(90))-and enabled -eq $true} -Properties LastLogonTimeStamp`

__Fonte:https://learn.microsoft.com/pt-br/training/modules/secure-windows-server-user-accounts/6-locate-problematic-accounts

## Usuarios inativos a mais de 12 semanas

`dsquery user -inactive 12 -limit 0 >>C:\temp\userinativo.txt`

## Forçar a troca de senha em massa

`Import-Module ActiveDirectory

Fonte:https://dicasdeinfra.com.br/como-encontrar-computadores-e-usuarios-inativos-no-ad-com-powershell/
Import-Csv "C:\temp\forcar.csv" | ForEach-Object {$samAccountName =$_."samAccountName"
Get-ADUser -Identity $samAccountName |
Set-ADUser -ChangePasswordAtLogon:$true
}`

## Lista members de um grupo
`Get-ADGroupMember -identity “NameGroup” | export-csv "c:\\GrupoName.csv" `

## Desabilitar usuário no AD
`Disable-ADAccount -Identity "AccountID"`

## Desabilitar usuarios em massa
`Import-Module ActiveDirectory
Import-Csv "C:\temp\desabilitar.csv" | ForEach-Object {$samAccountName =$_."samAccountName"
Get-ADUser -Identity $samAccountName |
Set-ADUser -Enable:$False
}`

## Usuarios inativos mais de 30 dias

`$LastLogonDate= (Get-Date).AddDays(-90)
Get-ADuser -Properties LastLogonTimeStamp -Filter {LastLogonTimeStamp -lt $LastLogonDate -and enabled -eq $true }| Sort LastLogonTimeStamp| FT Name, @{N='lastlogontimestamp'; E={[DateTime]::FromFileTime($_.lastlogontimestamp)}} -AutoSize`

## Enviar mensagem

`msg /server:maquina usuario * "Favor troca a sua senha urgentemente"   `
https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/msg


## Listar a data da expiração da senha

`Get-ADuser nomedousuario -Properties msDS-UserPasswordExpiryTimeComputed | select Name, {[datetime]::FromFileTime($_."msDS-UserPasswordExpiryTimeComputed")}`

## Lista de contas sem expiração de senha

* Import the AD module to the session

`Import-Module ActiveDirectory`

* Search for the users and export report

`get-aduser -filter * -properties Name, PasswordNeverExpires | where {
$_.passwordNeverExpires -eq "true" } |  Select-Object DistinguishedName,Name,Enabled |
Export-csv c:\temp\pw_never_expires.csv -NoTypeInformation`


## Alterar a data da troca de senha

* Carregar o atributo pwdLastSet em uma variável

`$User = Get-ADUser NomeDoUsuario -properties pwdlastset`

* Definir o valor 0 (zero) 

`$User.pwdlastset = 0`

`Set-ADUser -Instance $User`


* Definir o valor para -1

`$user.pwdlastset = -1`

`Set-ADUser -instance $User`


_Fonte:_http://itwayoflife.blogspot.com/2015/01/active-directory-alterando-data-de.html_

### Consultar a data da ultima data da troca de senha

`Get-ADUser USUARIO  -Properties * | select-object Name, @{Name='pwdLastSet';Expression={[DateTime]::FromFileTime($_.pwdLastSet)}}`

