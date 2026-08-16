Param(
    [string]$Username = "remoteuser",
    [string]$Password = "ChangeMe123!"
)

# Verifica execução como Administrador
If (-not ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltinRole] "Administrator")) {
    Write-Error "Execute este script como Administrador (Run as Administrator)."
    exit 1
}

Write-Output "Iniciando configuração RDP..."

# Criar ou atualizar usuário local (compatível com várias versões)
try {
    if (Get-Command Get-LocalUser -ErrorAction SilentlyContinue) {
        $user = Get-LocalUser -Name $Username -ErrorAction SilentlyContinue
        if ($null -eq $user) {
            $securePass = ConvertTo-SecureString $Password -AsPlainText -Force
            New-LocalUser -Name $Username -Password $securePass -FullName "Remote User" -PasswordNeverExpires:$true
            Write-Output "Usuário local '$Username' criado."
        } else {
            Write-Output "Usuário '$Username' já existe. Atualizando senha."
            $securePass = ConvertTo-SecureString $Password -AsPlainText -Force
            $user | Set-LocalUser -Password $securePass
        }
        Add-LocalGroupMember -Group "Remote Desktop Users" -Member $Username -ErrorAction SilentlyContinue
    } else {
        # Fallback para sistemas sem cmdlets de usuário (usa net user)
        $exists = (net user $Username | Out-String) -notmatch "The user name could not be found"
        if (-not $exists) {
            net user $Username $Password /add
            Write-Output "Usuário local '$Username' criado (net user)."
        } else {
            net user $Username $Password
            Write-Output "Usuário '$Username' já existia — senha atualizada (net user)."
        }
        net localgroup "Remote Desktop Users" $Username /add | Out-Null
    }
} catch {
    Write-Warning "Não foi possível criar/atualizar usuário automaticamente: $_"
}

# Habilitar RDP no registro
try {
    Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0 -Force
    Write-Output "RDP habilitado no registro (fDenyTSConnections = 0)."
} catch {
    Write-Warning "Falha ao alterar registro para habilitar RDP: $_"
}

# Garantir que o serviço Remote Desktop (TermService) esteja automático e iniciado
try {
    Set-Service -Name TermService -StartupType Automatic
    Start-Service -Name TermService -ErrorAction SilentlyContinue
    Write-Output "Serviço Remote Desktop configurado e iniciado."
} catch {
    Write-Warning "Falha ao iniciar/configurar TermService: $_"
}

# Abrir porta 3389 no firewall (regra Remote Desktop se existir, senão cria)
try {
    if (Get-NetFirewallRule -DisplayGroup "Remote Desktop" -ErrorAction SilentlyContinue) {
        Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
        Write-Output "Regra do grupo 'Remote Desktop' habilitada no Firewall."
    } else {
        New-NetFirewallRule -DisplayName "Allow RDP (3389)" -Direction Inbound -Protocol TCP -LocalPort 3389 -Action Allow
        Write-Output "Regra 'Allow RDP (3389)' criada no Firewall."
    }
} catch {
    Write-Warning "Falha ao configurar Firewall: $_"
}

Write-Output "Configuração concluída. Recomenda-se reiniciar a máquina."

# Exibe resumo e instruções rápidas
Write-Output "Resumo:"
Write-Output " - Usuário: $Username"
Write-Output " - Senha: $Password"
Write-Output " - Porta RDP: 3389 (confirme no painel do provedor que a porta está liberada)"
Write-Output "Se ainda não conseguir conectar: verifique firewall do provedor (security group / network rules) e reinicie a VM."
