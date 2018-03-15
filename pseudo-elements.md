## Pseudo elements

```html
<article class="myarticle">
  <h4>Title</h4>
</article>
```

```scss
.myarticle{
  width: 100%;
  position: relative;
  background-color: yellow;
  &:before{
    content: '';
    width: 100%;
    height: 10px;
    left: 0;
    top: 0;
    position: absolute;
    background-color: black;
  }
}
```

## References
[Pseudoelementos / developer mozilla.org](https://developer.mozilla.org/es/docs/Web/CSS/Pseudoelementos)