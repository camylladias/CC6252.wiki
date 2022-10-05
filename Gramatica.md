prog -> ’programa’ declara bloco ’fimprog’. 
declara -> (inteiro | decimal|booleano) Id (, Id)*.
bloco ->  (cmd)+ 
cmd -> cmdLeitura | cmdEscrita | cmdExpr | cmdSe | cmdFor | cmdWhile
cmdLeitura -> leia ’(’ Id ’)’. 
cmdEscrita -> escreva ’(’ Texto | Id ’)’. 
cmdSe ->  se ’(’ expr op_rel expr ’)’ ’{’ cmd+ ’}’ (senao ’{’ cmd+ ’}’)?
cmdExpr -> Id ’:’ ’=’ expr. 
cmdFor -> para ’(’ cmdExpr ‘,’  cp_rel NUM‘,’cmdExpr  ’)’ (parafinal ’{’ cmd+ ’}’)
cp_rel -> ’<’ | ’>’ | ’<’ ’=’ | ’>’ ’=’ | ’!’ ’=’ | ’=’ ’=’ 
expr -> expr ’+’ termo | expr ’-’ termo | termo
termo -> termo ’*’ fator | termo ’/’ fator | fator 
fator -> NUM | ID | ’(’ expr ’)’ 
texto -> ’ "’ (0-9 | a-z | A-Z | ’ ’ )+ ’ "’ 
NUM -> ([0-9])+ 
ID -> ([a-z] | [A-Z])([a-z] | [A-Z] | [0-9])* 
booleano -> True|False


para (int i=0,i<=10|id,i=i+2)
enquanto (true)
