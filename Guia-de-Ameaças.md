A ficha de ameaça é o template que será usado para a criação de inimigos encontrados pelos jogadores dentro da campanha. As ameaças variam em patamar, tamanho e nível de desafio, sendo usadas para testar as habilidades dos personagens em vários momentos da campanha.
Recomendo usar o [Sistema Onigiri](https://docs.google.com/spreadsheets/d/1-v7irLSemf6bmI6y5uCinO8pYZuHQfIFcyrRW4dWwis/edit) para gerar os atributos de sua ameaça antes de transferi-la diretamente para o Foundry.

## Criando uma ficha de ameaça
Ao criar um novo ator, escolha a opção "F&M_Ameaças" como template e atualize a ficha clicando no botão ao lado do seletor.
![image](https://github.com/user-attachments/assets/494e3517-0d80-4e63-8f8f-0aedb3e4d637) 

Esta será a aparência da ficha após atualizada:

![361082871-89d9ef4a-0c58-4ea2-bbdb-83c6f4cdefd6 1](https://github.com/user-attachments/assets/3f3a321e-3f65-4d64-816d-5596365f9f98)

Campos com uma borda branca podem ser preenchidos com texto, outros apenas por números e alguns são campos de escolha. Cada página possui campos diferentes que podem ser preenchidos ou selecionados, explicados abaixo.
### Página Fixa
Página que contém as informações básicas de toda a ficha, ficando sempre a mostra não importa a aba que está selecionada. Alguns campos são apenas de referência e puxados de outra aba.

![Pasted image 20240823215250](https://github.com/user-attachments/assets/68ec8930-203c-4d75-80cd-1b9ec3d4f743)

**Tipo:** Tipo de ameaça sendo criada (exemplo: Espírito Amaldiçoado).
**Grau:** Grau da ameaça, indo de Quarto grau até grau Especial.
**Técnica:** Técnica da ameaça, caso ela possua uma. (Exemplo: Chamas do Desastre)
**ND:** A ND da criatura. Note que a nd é limitada pelo patamar da criatura, seguindo as regras do Grimório das Maldições
**Patamar:** O patamar da ameaça, indo de Lacaio a Calamidade.
**Tamanho:** O tamanho da ameaça, indo de Minúscula a Colossal

### Página Principal
![Pasted image 20240823215352](https://github.com/user-attachments/assets/9fd65bcb-ae27-4b42-aa2d-5fdf9fff48a6)

A página contendo os campos básicos da ameaça. Recursos atuais são ligados com os campos de recurso máximos, o que impede interação até que estes sejam preenchidos primeiro. Por exemplo, para interagir com os campos de vida atuais, você primeiro precisa preencher os campos de vida máximos.
- **Atributos:** Campos dos seis atributos principais da criatura. Aceitam apenas números.
- **Resistências, Imunidades e Vulnerabilidades:** Campos para preencher com tudo que a resistências e reduções de dano, imunidades e vulnerabilidades que a ameaça possui.
- **Pontos de Vida e Pontos de Energia:** Auto explicativos. Preencha os campos "Máximo" antes de editar os atuais. Os temporários são independentes.
- **Atenção e Iniciativa:** Os valores de atenção e iniciativa da ameaça.
- **Movimento e Voo:** Quanto de movimento de cada tipo a ameaça possui. Preencha a caixa de voo apenas se a ameaça possuir este tipo de movimentação.
- **Ações e Ações Rápidas:** O número de ações e ações rápidas que a ameaça pode realizar dentro de combate. Caso ela não possua ações rápidas, deixe em branco.
- **Classe de Armadura e Classe de Dificuldade:** a CA e a CD que a ameaça possui. Preencha apenas o campo "Natural" e utilize o "outros" caso ela utilize uma habilidade que aumente esses valores.

### Página de Perícias
![Pasted image 20240823215123](https://github.com/user-attachments/assets/79a4abbe-6de0-4fb8-b1a4-738316da345f)

Possui todas as perícias do sistema, modificadas para funcionar de forma automatizada para ameaças. Todas as ameaças recém criadas com as pericias destreinadas (DT), enquanto os testes de resistência por padrão iniciam em fraco (FC).
 
Para indicar que a ameaça possui domínio em uma perícia, clique em um dos seletores na aba "Domínio" e altere de DT para DM que os bônus de domínio em perícia se ajustarão automaticamente. Caso queira alterar o bônus, utilize o campo "bônus" para aumentar ou diminuir manualmente os bônus da perícia.

Testes de Resistência possuem três níveis: Fraca (FC), Média (MD) e Forte (FR), seguindo a regra do grimório. Assim como domínio, os campos são preenchidos automaticamente ao escolher um dos tipos de resistência.

### Página de Habilidades
![Pasted image 20240823231951](https://github.com/user-attachments/assets/298c2005-b6cb-4ff4-8cc0-f52ff4ac6cb0)
A página principal onde ficam todas as ações e poderes de uma ameaça e onde você como mestre vai passar a maior parte do tempo. Ao abrir a página, a aba de Aptidões estará escondida, sendo preciso clicar em "Expandir" para torná-la visíviel. Preencha cada campo de acordo com as aptidões que a criatura possui e caso não possua nenhuma, apenas deixe em branco

### Criando Ações
Ameaças e Invocações possuem seu próprio compendium com ações e características. Em versões anteriores da ficha, ações eram criadas de forma simplista mas que pecava bastante no quesito customização. A versão nova muda esse fator, trazendo dois tipos de ações para ameaças:

#### Ataques
![Pasted image 20240823234352](https://github.com/user-attachments/assets/d8e59997-4d67-4c5e-8c89-ac416640cd90)

Ataques de ameaças agora são completamente customizáveis. Dentro do item de ataque existem campos onde você como mestre pode alterar para customizar e diferenciar ainda mais os ataques de cada ameaça.

- **Categoria de Ataque**: Toda ameaça possui um ou mais tipos de ataque diferentes. A categoria do ataque especifica se o ataque em questão é Corpo a Corpo ou a Distância.
- **Tipo de Dano**: Se refere ao tipo de dano causado pelo ataque da criatura. Uma ameaça baseada numa serpente pode ter dois ataques: uma mordida que causa dano venenoso e um ataque com sua cauda, que causa dano de impacto.
- **Importante**: Caso o ataque da ameaça cause dois dados diferentes de dano (como Eso, que causa uma quantidade diferente com dano venenoso e outra quantidade com dano de Impacto) ou possua uma habilidade que aumente os bônus e os dados de dano (Como Ryu Ishigori, que pode gastar PE para aumentar o dano de seu ataque desarmado) é recomendado que o mestre crie diversas Instâncias do mesmo ataque com os diferentes danos e custos presentes no ataque mas utilize apenas um deles para rolar o acerto. Usando os citados como exemplo:
  
Ryu Ishigori:
  
![Pasted image 20240823235302](https://github.com/user-attachments/assets/2cea2da2-5244-4932-bd10-f616435093e3)

Eso:
 
![Pasted image 20240823235634](https://github.com/user-attachments/assets/a9dbb345-8253-4d34-a5b1-93aead09e726)


  - **Alcance**: O alcance máximo que a ameaça pode atingir com seu ataque. Um ataque corpo a corpo tipicamente tem um alcance de 1,5m enquanto ataques a distância podem variar bastante.
  - **Custo em PE**: A quantidade gasta caso o ataque precise de PEs para ser usado. 
  - **Bônus de Acerto**: O bônus numérico de acerto padrão da criatura. É calculado é adicionado aos dados na rolagem de ataque. Escreva apenas o bônus, sem simbolos (Ex: se a ameaça possui +44 para acertar, digite apenas 44)
  - **Bônus de Dano:** O bônus numérico de dano que a criatura causa com um ataque. Normalmente, não é multiplicado em um crítico. Escreve apenas o bônus, sem simbolos (EX: Se a ameaça causa 5d8 + 46 de dano, escreva apenas 46)
  - **Dano Padrão e Dano Crítico:** Auto explicativos. Apenas escreva os dados de dano causados pela ameaça, que normalmente são dobrados em caso de crítico.  (ex: Dano padrão 2d12, Dano crítico 4d12) Caso a ameaça possua uma habilidade que altere a quantidade da dados em um crítico, mude de acordo.
  - **Descrição.** Uma breve descrição de como o ataque funciona.
#### Ação de Controle
![Pasted image 20240823234607](https://github.com/user-attachments/assets/a60d7230-48de-468a-91c4-94a9288d0191)

Ações de controle são ações que não se encaixam como um ataque comum. Geralmente, são ações que a criatura usa como segundo recurso, podendo causar dano em mais de um alvo ou aplicar diferentes condições, muitas vezes exigindo mais de uma ação por turno ou podendo ser usadas apenas um número de vezes por rodada ou por cena. Habilidades de Regeneração ou Expansões de Domínio são exemplos de ações de controle.

- **Teste de Resistência:** Caso a ação imponha um teste de resistência às criaturas afetadas, escolha entre Astúcia, Fortitude, Reflexos ou Vontade. Caso não possua teste para resistir, marque "nenhuma".
- **Dano Causado:** Caso a ação cause algum tipo de dano em sua execução, escreva aqui os dados de dano e seu bônus (ex: 4d10 + 26). Caso contrário, deixe em branco
- **Ações Usadas**: Número de ações utilizadas pela criatura ao usar esta ação de controle (mínimo de 1).
- **Custo em PE:** Custo da ação ao ser utilizada. Caso não possua custo, deixe em branco.
- **Vezes por Rodada ou Cena:** Caso a ação possua uso limitado por rodada ou por cena, escreva quantos usos a criatura possui em cada campo.
- **Descrição.** Uma breve descrição de como a ação funciona.

### Ações Rápidas e Características
Sendo bem mais simples que as anteriores, ambas consistem apenas em uma descrição de quais ações a ameaça pode realizar fora de seu turno, assim como quais poderes passivos ela possui. Esses poderes são atrelados ao funcionamento da criatura, como auras ou até mesmo poderes atrelados ao patamar dela, como Guarda Firme e Resistência Parcial ou Total.

![Pasted image 20240824135309](https://github.com/user-attachments/assets/d21eb13d-cdad-4c59-8190-f831be9e510b)
![Pasted image 20240824135326](https://github.com/user-attachments/assets/2acb1bbe-8ccf-4ff9-858a-a72d7311a875)


## Criando uma Ameaça 
Esta parte ainda está em construção.






