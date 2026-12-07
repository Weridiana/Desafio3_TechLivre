# Documentação do TechLivre

Este documento apresenta orientações básicas para acessar, utilizar e testar o MVP do **TechLivre**.

## 1. Sobre a plataforma

O TechLivre tem como objetivo facilitar o acesso gratuito a conteúdos, tutoriais, cursos e ferramentas relacionados à tecnologia, apoiando estudantes, iniciantes em programação e pessoas interessadas em desenvolver conhecimentos na área.

## 2. Links de acesso

### MVP público

- **Aplicativo:** [Adicionar o link público do MVP]
- **Versão de desenvolvimento/preview:** [Adicionar o link, se disponível]

### Ambientes de edição no Bubble

Estes endereços são destinados à edição do projeto no Bubble. Podem exigir login e permissões de acesso; não devem ser divulgados como se fossem o endereço público do aplicativo.

- **Web — página `index`:** <https://bubble.io/page?id=techlivre&tab=Design&name=index>
- **Mobile — página `Oportunidades`:** <https://bubble.io/page?id=techlivre&app_type=mobile&tab=Design&name=Oportunidades>

## 3. Como usar o aplicativo

1. Acesse o endereço público do MVP.
2. Caso o cadastro esteja disponível, crie uma conta ou entre com seus dados de acesso.
3. Explore os conteúdos, cursos, tutoriais ou recursos disponibilizados.
4. Utilize os formulários disponíveis, quando aplicável.
5. Consulte as informações e visualizações de dados oferecidas pela plataforma.

> As etapas podem variar conforme as funcionalidades efetivamente disponibilizadas na versão do MVP. Atualize esta seção quando os fluxos finais estiverem validados.

## 4. Como testar o MVP

Os testes abaixo servem como roteiro inicial de validação. Registre o resultado de cada teste e informe se a funcionalidade está implementada, parcialmente implementada ou ainda não disponível.

| Teste | Ação | Resultado esperado |
|---|---|---|
| Cadastro | Preencher e enviar o formulário de cadastro, caso esteja disponível. | O sistema deve apresentar retorno adequado e registrar o cadastro conforme as regras implementadas. |
| Acesso a conteúdos | Abrir a área de conteúdos ou oportunidades. | Os itens disponíveis devem ser apresentados de forma clara e permitir a consulta das informações. |
| Envio de formulário | Preencher e enviar um formulário disponível. | O sistema deve validar os campos e informar se o envio foi realizado. |
| Visualização de dados | Acessar a área que apresenta dados ou informações. | As informações disponíveis devem ser exibidas de forma compreensível e coerente. |
| Navegação mobile | Acessar a experiência mobile e abrir a página de oportunidades. | O conteúdo deve ser legível e os elementos de navegação devem funcionar adequadamente no dispositivo. |

## 5. Registro dos testes

Use este modelo para documentar cada execução:

- **Data do teste:** [DD/MM/AAAA]
- **Responsável:** [Nome]
- **Ambiente utilizado:** [MVP público / desenvolvimento]
- **Funcionalidade testada:** [Nome da funcionalidade]
- **Resultado:** [Aprovado / Reprovado / Não aplicável]
- **Comportamento observado:** [Descrever o que aconteceu]
- **Evidência:** [Nome do arquivo de imagem na pasta `screenshots/`, se houver]
- **Observações:** [Descrever problemas ou sugestões]

## 6. Capturas de tela

As evidências visuais devem ser salvas na pasta [`screenshots/`](screenshots/). Evite incluir dados pessoais, senhas, e-mails ou outras informações privadas nas imagens.

## 7. Atualização da documentação

Sempre que uma funcionalidade for adicionada, removida ou alterada, atualize este documento e registre a mudança no [`changelog.md`](changelog.md). Mantenha os links públicos atualizados e diferencie-os dos links internos do editor Bubble.
