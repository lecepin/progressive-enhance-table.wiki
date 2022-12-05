<img width="284" alt="image" src="https://user-images.githubusercontent.com/11046969/205537356-e36b3858-42bd-4c80-8bfb-7c25a76f0051.png">

***

1. table 必须指定 width: 100%，否则无法实现水平滚动，宽度强行压缩。（safari 下，直接在 DevTools 下修改 css 属性，有些场景并不生效，如这个。必须修改文件，然后刷新生效）

![image](https://user-images.githubusercontent.com/11046969/205538381-5b06f1f8-77ac-48e8-a809-6ff723013da5.png)

> ~~这样会存在，小于容器宽度时，按最小容器宽度缩进的问题。可能只能判断浏览器，进行 JS 修正此属性。~~
> 这里还真不能 js 去动态设置。必须在第一次进来的时候，css 内就有 width:100% 才行，渲染完了，去不去掉都不影响。

```js
// Safari 宽度兼容问题，必须先在css中设置宽度100%，随后任意值都可以。不然无效，即便js修改这个值
React.useEffect(() => {
  if (!refTable.current || propAutoWidth) {
    return;
  }

  [
    refTable.current.querySelector(":scope > .PE-Body > table"),
    refTable.current.querySelector(":scope > .PE-header > table"),
  ].forEach((el: HTMLElement) => {
    if (el) {
      el.style.width = "unset";
    }
  });
}, [refTable.current, propAutoWidth]);
```

2. 粘性的 td/th 不能修改 display: flex，否则不能实现粘性效果，必须是 table-cell：

![image](https://user-images.githubusercontent.com/11046969/205538119-5f9e452a-8eb9-4a25-9bed-04bcb910c5cd.png)

3. unselectable 不支持

原：

```js
document.body.setAttribute("unselectable", "on");
```

修正在 html 节点处理（避免兼容性，直接用class）：

```js
document.documentElement.classList.add("PE-Resize-no-select");
```