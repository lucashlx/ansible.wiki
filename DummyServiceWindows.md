Solução prática (sem NSSM/terceiros): gerar um serviço com PowerShell

Você pode gerar um executável de serviço localmente (sem baixar nada) usando Add-Type do PowerShell — ou seja, “compila” na hora, sem precisar instalar SDK ou usar NSSM. O serviço abaixo trava no Stop de propósito, ficando eternamente em “Stopping…”.

Rode o PowerShell como Administrador e execute:

# 1) Caminho do exe
$Out = 'C:\Windows\Temp\DummyHangSvc.exe'

# 2) Código C# de um serviço que trava no OnStop
$code = @"
using System;
using System.ServiceProcess;
using System.Threading;

public class DummyHangService : ServiceBase
{
    private Thread worker;

    public DummyHangService()
    {
        this.ServiceName = "DummyHangService";
        this.CanStop = true;
        this.CanShutdown = true;
        this.CanPauseAndContinue = false;
        this.AutoLog = true;
    }

    protected override void OnStart(string[] args)
    {
        worker = new Thread(() => { while (true) Thread.Sleep(1000); });
        worker.IsBackground = true;
        worker.Start();
    }

    protected override void OnStop()
    {
        // Simular "stopping" infinito
        Thread.Sleep(Timeout.Infinite);
    }

    public static void Main()
    {
        ServiceBase.Run(new DummyHangService());
    }
}
"@

# 3) Gerar o executável do serviço (sem ferramentas externas)
Add-Type -TypeDefinition $code `
         -ReferencedAssemblies 'System.ServiceProcess.dll' `
         -OutputAssembly $Out `
         -OutputType ConsoleApplication

# 4) Criar o serviço no SCM
sc.exe create DummyHangService binPath= "$Out" start= demand type= own
sc.exe description DummyHangService "Serviço de teste que trava no Stop (simulação de 'Stopping…' eterno)"

# (Opcional) aumentar o timeout do SCM para aparecer "Stopping…" por mais tempo
# HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\ServicesPipeTimeout (DWORD em ms)
# Ex.: 180000 = 3 minutos
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control' -Name 'ServicesPipeTimeout' -PropertyType DWord -Value 180000 -Force | Out-Null

# 5) Teste
Start-Service DummyHangService
# Agora tente parar:
# Stop-Service DummyHangService   # <- ficará preso em "Stopping..."

Como “destravar” e remover depois

Como ele nunca conclui o stop, você vai precisar matar o processo e deletar o serviço:

# Forçar término do processo do serviço
Get-Process -Name DummyHangSvc -ErrorAction SilentlyContinue | Stop-Process -Force

# Excluir o serviço
sc.exe delete DummyHangService

# (Opcional) remover o exe
Remove-Item 'C:\Windows\Temp\DummyHangSvc.exe' -Force -ErrorAction SilentlyContinue


Por que isso funciona?
Porque este binário realmente é um serviço Windows (usa ServiceBase.Run), então o SCM aceita iniciar/gerenciar. E como o OnStop() fica em Sleep(Timeout.Infinite), o estado fica “Stopping…” (pendente) até o timeout do SCM — ou indefinidamente, conforme sua necessidade de teste.

Se quiser, eu adapto o script para:

Escrever logs em arquivo/event viewer,

Travar só em determinadas condições,

Ter parâmetros (por exemplo, tempo de “hang” configurável).
<img width="1600" height="797" alt="image" src="https://github.com/user-attachments/assets/87b3988d-bbac-40d6-9cd0-1cf13658b73d" />
