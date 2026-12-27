
let numeros = [1,2,3,4,5,6,7,8,9,1];

let soma = 0

for(let i = 0; i < numeros.length; i++) {soma = soma + numeros[i];}

console.log(soma);


em numeros[i], os numeros da variavel numeros são percorridos, então numeros[i] = 1,2,3,4,5,6,7,8,9,1, logo se eu faço soma + numeros[i], resulta na soma de todos os numeros percorridos dentro de numeros[i]

da mesma maneira em que se eu fizesse soma + numeros[2,3], resultaria em 7, pois se soma = 0 e numeros[2,3] = 7 (devido a posiçao dele no array, posiçao 2 = numero 3, posiçao 3 = numero 4)

:)

