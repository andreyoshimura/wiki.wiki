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

## Alterar data da expiração de senha

`@echo off
Set /p username=Digite o nome:
Set /p expiration_date=nova data:
net user %username% /expires:%expiration_date%`

## Alterar a data de expiração de senha powershell

Ao executar o script acima, ele solicitará o nome de usuário para o qual você deseja definir a data de expiração da senha. Em seguida, você deverá digitar a nova data de expiração no formato MM/DD/AAAA (mês/dia/ano). O script usa os cmdlets do módulo ActiveDirectory para buscar o usuário, desativar a opção de senha nunca expira (PasswordNeverExpires), expirar a senha atual (PasswordExpired), forçar a alteração da senha no próximo logon (ChangePasswordAtLogon), e definir a data de expiração da conta (AccountExpirationDate).

Lembre-se de executar o script com privilégios de administrador ou como um usuário com permissões suficientes no domínio para alterar as configurações do usuário.

Certifique-se de ter o módulo ActiveDirectory instalado. Caso não tenha, você pode instalá-lo através do PowerShell com o seguinte comando: Install-Module -Name ActiveDirectory.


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

## Listar a data da expiração da senha

`Get-ADuser nomedousuario -Properties msDS-UserPasswordExpiryTimeComputed | select Name, {[datetime]::FromFileTime($_."msDS-UserPasswordExpiryTimeComputed")}`

## Alterar a data da troca de senha

`$User = Get-ADUser NomeDoUsuario -properties pwdlastset
$User.pwdlastset = 0
Set-ADUser -Instance $User
$user.pwdlastset = -1
Set-ADUser -instance $User`

### Consultar a data da ultima troca da senha

`$user = Get-ADUser Nome DoUsuario -Properties pwdlastset
Get-Date($user.pwdlastset)`