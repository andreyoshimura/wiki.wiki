`Import-Module activedirectory
Get-ADUser -Properties * -Filter * | ?{$_.LastLogonDate -lt (Get-Date).adddays(-90)}|%{$_.SamAccountName}`

* Contas sem autenticar a mais de 90 dias

`Get-ADUser -Filter {Enabled -eq $true -and PasswordNeverExpires -eq $true}`

`Get-ADUser -Filter {LastLogonTimeStamp -lt (Get-Date).Adddays(-(90))-and enabled -eq $true} -Properties LastLogonTimeStamp`

__Fonte:https://learn.microsoft.com/pt-br/training/modules/secure-windows-server-user-accounts/6-locate-problematic-accounts

* Usuarios inativos a mais de 12 semanas

`dsquery user -inactive 12 -limit 0 >>C:\temp\userinativo.txt`

* Forçar a troca de senha em massa

`Import-Module ActiveDirectory

Fonte:https://dicasdeinfra.com.br/como-encontrar-computadores-e-usuarios-inativos-no-ad-com-powershell/
Import-Csv "C:\temp\forcar.csv" | ForEach-Object {$samAccountName =$_."samAccountName"
Get-ADUser -Identity $samAccountName |
Set-ADUser -ChangePasswordAtLogon:$true
}`

* Lista members de um grupo
`Get-ADGroupMember -identity “NameGroup”`

* Desabilitar usuário no AD
`Disable-ADAccount -Identity "AccountID"`

* Desabilitar usuarios em massa
`Import-Module ActiveDirectory
Import-Csv "C:\temp\desabilitar.csv" | ForEach-Object {$samAccountName =$_."samAccountName"
Get-ADUser -Identity $samAccountName |
Set-ADUser -Enable:$False
}`

* Usuarios inativos mais de 30 dias

`$LastLogonDate= (Get-Date).AddDays(-90)
Get-ADuser -Properties LastLogonTimeStamp -Filter {LastLogonTimeStamp -lt $LastLogonDate -and enabled -eq $true }| Sort LastLogonTimeStamp| FT Name, @{N='lastlogontimestamp'; E={[DateTime]::FromFileTime($_.lastlogontimestamp)}} -AutoSize`

* Enviar mensagem

`msg /server:maquina usuario * "Favor troca a sua senha urgentemente"   `
https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/msg

* Alterar data da expiração de senha

`@echo off
Set /p username=Digite o nome:
Set /p expiration_date=nova data:
net user %username% /expires:%expiration_date%`

* Alterar a data de expiração de senha powershell

`$Username = Read-Host "Digite o nome de usuário"
$ExpirationDate = Read-Host "Digite a nova data de expiração (MM/DD/AAAA)"

$User = Get-ADUser -Identity $Username
if ($User -ne $null) {
    Set-ADUser -Identity $Username -PasswordNeverExpires $false
    Set-ADUser -Identity $Username -PasswordExpired $true
    Set-ADUser -Identity $Username -ChangePasswordAtLogon $true
    Set-ADUser -Identity $Username -AccountExpirationDate (Get-Date $ExpirationDate -Format "MM/dd/yyyy")
    Write-Host "Data de expiração da senha definida com sucesso."
} else {
    Write-Host "Usuário não encontrado."
}
`