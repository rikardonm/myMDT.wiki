# PCE -> Problemas Comuns Encontrados

Abaixo alguns problemas reportados, algumas soluções para possíveis problemas. Por favor, envie uma mensagem com o seu problema, assim ele pode ser inserido aqui.

### o TeXstudio não reconhece _labels_ criados.

1. no ambiente de imagens (figure enviroment, _\begin{figure}_), _\label{xx}_ deve sempre ser inserido após o _\caption{xy}_.
2. __Idefix -> Refresh Structure + Refresh Language Model__ pode resolver alguns problemas, quando arquivos novos são inseridos e não foram compilados ainda.

### erro na hora de compilar os arquivos pela primeira vez

Erros de pacotes, como "xxx.sty not found" são, geralmente, problemas com a instalação do MikTex.

#### "Eu já tinha o LaTeX instalado antes"

bem provável que os pacotes estejam desatualizados. uma atualização pode resolver o problema. se há algum erro com __"l3 kernel too old"__, pode ser um erro do biblatex. Este problema pode ser resolvido com a remoção do pacote "biblatex", e suas extensões, pelo _Package Manger_ do MikTeX. É necessário notar que o MikTeX oferece dois _Package Managers_, sendo um (Admin) e outro não. É recomendado a remoção/atualização dos pacotes nestes dos "aplicativos".

#### "Primeira vez usando o LaTeX"

Pode ser o resultado de uma configuração infeliz do MikTex. Desinstalado e reinstalado (com a opção _"Install missing packages on the fly"_ = __YES__) pode resolver o problema.


