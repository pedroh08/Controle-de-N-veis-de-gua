# Controle-de-Niveis-de-agua
# OLA, BEM VINDO AO MEU PERFIL😊

## O objetivo desse projeto é em meio das cores alertar o nivel da agua
## A linguagem utilizada foi Python
from colorama import Fore, Style, init

init(autoreset=True)

niveis = [
    "Nível 1 - Muito baixo (crítico)",
    "Nível 2 - Baixo",
    "Nível 3 - Médio",
    "Nível 4 - Alto",
    "Nível 5 - Muito alto (alerta)"
]

def definir_cor(nivel):
    if nivel == 1:
        return Fore.RED
    elif nivel == 2:
        return Fore.YELLOW
    elif nivel == 3:
        return Fore.GREEN
    elif nivel == 4:
        return Fore.CYAN
    elif nivel == 5:
        return Fore.BLUE
    else:
        return Fore.WHITE

for i in range(len(niveis)):
    cor = definir_cor(i + 1)
    print(cor + niveis[i] + Style.RESET_ALL)


## Para executar o codigo com êxito deve instalar o aplicativo do python no site oficial (site a seguir)

</div id="badges">
<a href = https://www.python.org/downloads/>
<img src="https://ease-educators.com/wp-content/uploads/2024/03/python.png" title="python" alt="python" width="200" height="200"/>
</a>
</div>
