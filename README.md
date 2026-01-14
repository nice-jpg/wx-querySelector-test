# Query Selector验证

页面结构:
  view.home-container
    card.nice-card
      (component)
      q-box.cardbox
        (component)
        #box-text

## Inbound Query
从page开始，查询'.nice-card >>> #box-text'
结果：
[inbound](./static/inbound.png)

## Outbound Query
从page开始，查询'.card-box >>> #box-text'
结果：
[outbound](./static/outbound.png)