# Modelo de Domínio

![](https://github.com/VitorAcosta/Sistema-de-Judocas/blob/42e87df7a30175dfb3fb0c253d03d028f2c25482/documentos/DiagramasJude/Diagrama%20de%20Dominio.png)

## Observações
1. No Sistema haverá cadastro de alunos e profesores. As duas entidades possuem atributos em comum que foram colocados na classe Filiado.
2. Foi preferido agregação ao invés de herança devido às associações das classes. Um aluno pode ser “promovido” a professor, e nesse caso ele deverá continuar com o mesmo número de filiado. No sistema deverá ser cadastrado um professor, relacionando-o a um filiado (aluno) já cadastrado no sistema. Um professor poderá se associar com váriasentidades, enquanto um aluno só pode se associar com uma.