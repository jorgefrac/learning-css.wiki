[] https://www.educative.io/collection/5191711974227968/5641332169113600
[] https://developer.mozilla.org/es/docs/Web/CSS/Selectores_atributo
[] https://developer.mozilla.org/es/docs/Web/CSS/Pseudoelementos

## Comments

```css
/*My comment*/

/*
- More comments...
*/
```

## ID
```css
/*Good*/
#header{

}

/*Bad*/
#1header{

}

/*Correct*/
#header1{

}
```

## Nested
```scss
.header{
  &.is-fixed{
    position: fixed;
  }
}
```

```scss
.header{
  color: red;
  .navigation{
    position: relative;
  }
}
```

```scss
.header,
.footer{
  color: red;
}
```