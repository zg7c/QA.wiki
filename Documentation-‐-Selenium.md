<p><strong>Relat&oacute;rio de Execu&ccedil;&atilde;o de Testes</strong></p>
<p><span style="font-weight: 400;">M&oacute;dulo: Autentica&ccedil;&atilde;o / Login</span></p>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td>
<p><strong>Aplica&ccedil;&atilde;o sob teste</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">sauce-demo.myshopify.com/account/login</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>M&oacute;dulo</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Autentica&ccedil;&atilde;o de usu&aacute;rio (login)</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Ferramentas</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Selenium WebDriver (Python) + pytest</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Tipo de teste</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Funcional, negativo, limites e seguran&ccedil;a b&aacute;sica (input malicioso)</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Respons&aacute;vel</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Jos&eacute; Guilherme Chimilovski &mdash; QA Analyst</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Total de casos executados</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">15</span></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h1><span style="font-weight: 400;">1. Resumo Executivo</span></h1>
<p><span style="font-weight: 400;">Foram executados 15 casos de teste automatizados cobrindo cen&aacute;rios positivos, negativos, de limite e de seguran&ccedil;a b&aacute;sica na tela de login. Do total, 3 caso(s) passaram (20%) e 12 caso(s) falharam (80%). A alta taxa de falhas concentra-se em cen&aacute;rios negativos que deveriam bloquear o acesso e n&atilde;o bloquearam, indicando uma poss&iacute;vel falha sist&ecirc;mica na valida&ccedil;&atilde;o de credenciais no backend de autentica&ccedil;&atilde;o, e n&atilde;o apenas falhas pontuais e isoladas.</span></p>
<p><em><span style="font-weight: 400;">Recomenda-se valida&ccedil;&atilde;o manual imediata dos casos cr&iacute;ticos (BUG-01 e BUG-05) por um segundo QA ou pelo time de desenvolvimento, para confirmar se o acesso autenticado de fato ocorre (ex.: presen&ccedil;a de nome do cliente, op&ccedil;&atilde;o de logout, acesso a dados da conta) antes de abrir os defeitos formalmente no sistema de gest&atilde;o de bugs.</span></em></p>
<table>
<tbody>
<tr>
<td>
<p><strong>Total de Casos</strong></p>
</td>
<td>
<p><strong>Passou</strong></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>15</strong></p>
</td>
<td>
<p><strong>3</strong></p>
</td>
<td>
<p><strong>12</strong></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h1><span style="font-weight: 400;">2. Resultados Detalhados por Caso de Teste</span></h1>
<table>
<tbody>
<tr>
<td>
<p><strong>ID</strong></p>
</td>
<td>
<p><strong>Cen&aacute;rio</strong></p>
</td>
<td>
<p><strong>Tipo</strong></p>
</td>
<td>
<p><strong>Resultado</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-01</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Login com credenciais v&aacute;lidas</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Positivo</span></p>
</td>
<td>
<p><strong>Passou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-02</span></p>
</td>
<td>
<p><span style="font-weight: 400;">E-mail vazio</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-03</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Senha vazia</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-04</span></p>
</td>
<td>
<p><span style="font-weight: 400;">E-mail e senha vazios</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-05</span></p>
</td>
<td>
<p><span style="font-weight: 400;">E-mail apenas com espa&ccedil;os em branco</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-06</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Senha apenas com espa&ccedil;os em branco</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-07</span></p>
</td>
<td>
<p><span style="font-weight: 400;">E-mail com espa&ccedil;os nas extremidades (trim)</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Positivo</span></p>
</td>
<td>
<p><strong>Passou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-08</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Senha case sensitive (case alterado)</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-09</span></p>
</td>
<td>
<p><span style="font-weight: 400;">E-mail case insensitive</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Positivo</span></p>
</td>
<td>
<p><strong>Passou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-10</span></p>
</td>
<td>
<p><span style="font-weight: 400;">E-mail em formato inv&aacute;lido</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-11</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Senha incorreta com e-mail correto</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-12</span></p>
</td>
<td>
<p><span style="font-weight: 400;">E-mail n&atilde;o cadastrado</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-13</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Tentativa de SQL Injection no e-mail</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Seguran&ccedil;a</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-14</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Senha extremamente longa</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo / Limite</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-weight: 400;">TC-15</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Espa&ccedil;o no meio do e-mail</span></p>
</td>
<td>
<p><span style="font-weight: 400;">Negativo</span></p>
</td>
<td>
<p><strong>Falhou</strong></p>
</td>
</tr>
</tbody>
</table>
<h1><span style="font-weight: 400;">3. Defeitos Identificados</span></h1>
<p><em><span style="font-weight: 400;">As falhas foram agrupadas por causa raiz / comportamento observado, evitando duplicidade de defeitos com a mesma origem.</span></em></p>
<h2><span style="font-weight: 400;">BUG-01 &mdash; Autentica&ccedil;&atilde;o aceita credenciais vazias, incorretas ou inexistentes</span></h2>
<table>
<tbody>
<tr>
<td>
<p><strong>Severidade</strong></p>
</td>
<td>
<p><strong>Cr&iacute;tica</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>Prioridade</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Alta</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Casos relacionados</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">TC-02, TC-03, TC-04, TC-11, TC-12</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Passos para reproduzir</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">1) Acessar a p&aacute;gina de login. 2) Preencher o e-mail e/ou senha com valores vazios, incorretos ou n&atilde;o cadastrados. 3) Clicar em "Sign In".</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado esperado</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">O sistema deve rejeitar a tentativa e exibir a mensagem "Incorrect email or password.", permanecendo na p&aacute;gina de login.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado obtido</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">O sistema redireciona o usu&aacute;rio para fora de /account/login, indicando autentica&ccedil;&atilde;o bem-sucedida mesmo com credenciais inv&aacute;lidas ou ausentes.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Impacto</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Compromete o controle de acesso da aplica&ccedil;&atilde;o. Qualquer usu&aacute;rio pode potencialmente acessar a &aacute;rea autenticada sem credenciais v&aacute;lidas.</span></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2><span style="font-weight: 400;">BUG-02 &mdash; Valida&ccedil;&atilde;o de senha n&atilde;o &eacute; case sensitive</span></h2>
<table>
<tbody>
<tr>
<td>
<p><strong>Severidade</strong></p>
</td>
<td>
<p><strong>Alta</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>Prioridade</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Alta</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Casos relacionados</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">TC-08</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Passos para reproduzir</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">1) Acessar a p&aacute;gina de login. 2) Informar e-mail v&aacute;lido e a senha correta com o case invertido (mai&uacute;sculas/min&uacute;sculas trocadas). 3) Clicar em "Sign In".</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado esperado</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">A autentica&ccedil;&atilde;o deve falhar, pois a senha correta n&atilde;o corresponde &agrave; informada.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado obtido</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">A autentica&ccedil;&atilde;o &eacute; conclu&iacute;da com sucesso mesmo com o case da senha alterado.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Impacto</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Reduz a robustez da senha como fator de seguran&ccedil;a, facilitando ataques de for&ccedil;a bruta e adivinha&ccedil;&atilde;o.</span></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2><span style="font-weight: 400;">BUG-03 &mdash; Campos aceitos apenas com espa&ccedil;os em branco</span></h2>
<table>
<tbody>
<tr>
<td>
<p><strong>Severidade</strong></p>
</td>
<td>
<p><strong>Alta</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>Prioridade</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">M&eacute;dia</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Casos relacionados</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">TC-05, TC-06</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Passos para reproduzir</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">1) Acessar a p&aacute;gina de login. 2) Preencher e-mail e/ou senha somente com espa&ccedil;os em branco. 3) Clicar em "Sign In".</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado esperado</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">O sistema deve tratar o campo como vazio (ap&oacute;s trim) e rejeitar a tentativa.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado obtido</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">O sistema aceita o valor e autentica o usu&aacute;rio como se os campos fossem v&aacute;lidos.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Impacto</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Indica aus&ecirc;ncia de sanitiza&ccedil;&atilde;o/trim no backend antes da valida&ccedil;&atilde;o, mesma causa raiz do BUG-01.</span></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2><span style="font-weight: 400;">BUG-04 &mdash; Formato de e-mail inv&aacute;lido n&atilde;o &eacute; validado antes do envio</span></h2>
<table>
<tbody>
<tr>
<td>
<p><strong>Severidade</strong></p>
</td>
<td>
<p><strong>M&eacute;dia</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>Prioridade</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">M&eacute;dia</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Casos relacionados</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">TC-10, TC-15</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Passos para reproduzir</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">1) Acessar a p&aacute;gina de login. 2) Informar um e-mail em formato inv&aacute;lido (sem @, ou com espa&ccedil;o no meio do endere&ccedil;o). 3) Clicar em "Sign In".</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado esperado</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">O sistema deve rejeitar o formato inv&aacute;lido, idealmente com valida&ccedil;&atilde;o client-side antes mesmo do submit.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado obtido</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">O sistema processa o valor e autentica normalmente.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Impacto</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Aumenta a superf&iacute;cie de dados inconsistentes chegando ao backend e mascara erros de digita&ccedil;&atilde;o do usu&aacute;rio.</span></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2><span style="font-weight: 400;">BUG-05 &mdash; Aplica&ccedil;&atilde;o vulner&aacute;vel / n&atilde;o resiliente a payload de SQL Injection no campo de e-mail</span></h2>
<table>
<tbody>
<tr>
<td>
<p><strong>Severidade</strong></p>
</td>
<td>
<p><strong>Cr&iacute;tica</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>Prioridade</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Alta</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Casos relacionados</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">TC-13</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Passos para reproduzir</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">1) Acessar a p&aacute;gina de login. 2) Informar ' OR '1'='1 no campo de e-mail e qualquer valor no campo de senha. 3) Clicar em "Sign In".</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado esperado</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">A tentativa deve ser rejeitada como e-mail/senha incorretos, sem qualquer comportamento an&ocirc;malo.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado obtido</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">O sistema autentica o usu&aacute;rio com sucesso ao submeter o payload.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Impacto</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Risco de seguran&ccedil;a grave. Requer investiga&ccedil;&atilde;o imediata do time de backend/seguran&ccedil;a para confirmar se h&aacute; inje&ccedil;&atilde;o real de SQL ou apenas o mesmo problema de valida&ccedil;&atilde;o do BUG-01 sendo disparado por esse payload espec&iacute;fico.</span></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2><span style="font-weight: 400;">BUG-06 &mdash; Aus&ecirc;ncia de limite no tamanho do campo de senha</span></h2>
<table>
<tbody>
<tr>
<td>
<p><strong>Severidade</strong></p>
</td>
<td>
<p><strong>Baixa</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>Prioridade</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Baixa</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Casos relacionados</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">TC-14</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Passos para reproduzir</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">1) Acessar a p&aacute;gina de login. 2) Informar e-mail v&aacute;lido e uma senha com 2000 caracteres (incorreta). 3) Clicar em "Sign In".</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado esperado</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">O sistema deve rejeitar a senha incorreta independentemente do tamanho, e idealmente limitar o tamanho aceito no campo.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Resultado obtido</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">O sistema autentica o usu&aacute;rio mesmo com uma senha claramente incorreta e de tamanho incomum.</span></p>
</td>
</tr>
<tr>
<td>
<p><strong>Impacto</strong></p>
</td>
<td>
<p><span style="font-weight: 400;">Mesma causa raiz do BUG-01; tamanho do campo em si n&atilde;o trava a aplica&ccedil;&atilde;o, mas refor&ccedil;a a falha de valida&ccedil;&atilde;o de credenciais.</span></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h1><span style="font-weight: 400;">4. Recomenda&ccedil;&otilde;es</span></h1>
<ul>
<li style="font-weight: 400;"><span style="font-weight: 400;">Confirmar manualmente, em ambiente controlado, se o acesso p&oacute;s-"login" nos cen&aacute;rios negativos representa autentica&ccedil;&atilde;o real (ex.: dados da conta vis&iacute;veis) ou apenas uma falha de redirecionamento na aplica&ccedil;&atilde;o de teste.</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Priorizar a corre&ccedil;&atilde;o de BUG-01 e BUG-05 antes de qualquer libera&ccedil;&atilde;o, dado o impacto direto em controle de acesso e seguran&ccedil;a.</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Implementar valida&ccedil;&atilde;o server-side de e-mail/senha (incluindo trim de espa&ccedil;os) antes de qualquer verifica&ccedil;&atilde;o de credenciais.</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Adicionar testes de regress&atilde;o para os seis defeitos identificados, garantindo que futuras corre&ccedil;&otilde;es n&atilde;o sejam revertidas.</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Reexecutar a su&iacute;te completa ap&oacute;s as corre&ccedil;&otilde;es e atualizar este relat&oacute;rio com os novos resultados.</span></li>
</ul>
<h1><span style="font-weight: 400;">5. Anexo &mdash; Refer&ecirc;ncia T&eacute;cnica</span></h1>
<p><span style="font-weight: 400;">Script de automa&ccedil;&atilde;o: test_login_sauce_demo.py (Selenium WebDriver + pytest).</span></p>
<p><em><span style="font-weight: 400;">Locators utilizados: #customer_email, #customer_password, input[type='submit'], .errors li.</span></em></p>
<p>&nbsp;</p>