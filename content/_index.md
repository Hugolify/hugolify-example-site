---
isIndex: true
title: Home
hero:
  surtitle: Framework Hugo + Headless CMS
  title: Hugolify demo website
  text: This is a demo of a Github template for build easily a fast, accessible friendly and low carbon website!
  cta:
    url: '#main'
    text: Discover
    blank: false
  cta_second:
    url: https://www.hugolify.io/
    text: Discover Hugolify
    blank: true
blocks:
  - type: editorial
    ui:
      grid: container
      direction: ltr
    surtitle: Page builder
    title: Page builder
    text: >-
      Phasellus **tellus** purus, pellentesque eu velit vel, faucibus maximus nunc.

      Donec ut eros sit amet ipsum pulvinar sagittis.
    ctas:
      - blank: false
        text: Button
        url: "#"
    image:
      src: https://res.cloudinary.com/uncinq/image/upload/v1782294171/anders-jilden-Sc5RKXLBjGg-unsplash_rafux6.jpg
  - type: informations
    ui:
      grid: container
      column: 4
    heading:
      surtitle: Grid container / Column 4 / Icons
      title: Lorem ipsum dolor sit amet
      text: Phasellus tellus purus, pellentesque eu velit vel, faucibus maximus nunc.
    items:
      - title: Lorem ipsum
        text: Nam eleifend nisl tellus, porta lacinia lectus sollicitudin non.
        icon: cloud-rain
      - title: Lorem ipsum
        text: Nam eleifend nisl tellus, porta lacinia lectus sollicitudin non.
        icon: cloud-sun
      - title: Lorem ipsum
        text: Nam eleifend nisl tellus, porta lacinia lectus sollicitudin non.
        icon: cloudy
      - title: Lorem ipsum
        text: Nam eleifend nisl tellus, porta lacinia lectus sollicitudin non.
        icon: sun
  - type: editorial
    ui:
      grid: container
      direction: rtl
      theme: accent
    surtitle: Direction rtl / Theme accent
    title: Quisque eget magna nec nunc scelerisque posuere nec at eros.
    text: >-
      Phasellus **tellus** purus, pellentesque eu velit vel, faucibus maximus nunc.

      Donec ut eros sit amet ipsum pulvinar sagittis.
    ctas:
      - blank: false
        text: Button
        url: "#"
    image:
      src: https://res.cloudinary.com/uncinq/image/upload/v1782294171/anders-jilden-Sc5RKXLBjGg-unsplash_rafux6.jpg
  - type: datas
    ui:
      grid: container
      column: 3
    heading:
      surtitle: Grid container / Column 3 / Gauge
      title: Lorem ipsum dolor sit amet
      text: Phasellus tellus purus, pellentesque eu velit vel, faucibus maximus nunc.
    show_color: true
    show_gauge: true
    items:
      - value: 90
        title: Faucibus
        text: Maecenas semper urna enim, viverra faucibus tellus bibendum sed
        suffix: '%'
        limit: 100
      - value: 45
        title: Quisque consectetur
        text: Mauris convallis ante eu nisl iaculis efficitur.
        suffix: '%'
        limit: 100
      - value: 66
        title: Morbi placerat erat
        text: Proin sagittis faucibus tortor, rutrum facilisis erat volutpat ut.
        suffix: '%'
        limit: 100
  - type: latest
    ui:
      grid: container
    count: 3
    show_more: true
    section: posts
    heading:
      title: Latest posts
  - type: paragraph-list
    ui:
      grid: container
      column: 2
      theme: dark
    heading:
      surtitle: Grid container / Column 2 / Theme dark
      title: Lorem ipsum dolor sit amet
    items:
      - surtitle: Surtitle
        title: Quisque eget magna nec nunc scelerisque posuere.
        text: Nulla placerat ipsum pulvinar mauris lacinia, vel consectetur sem ullamcorper. Pellentesque nec nisi nunc.
        ctas:
          - url: /
            text: CTA text
            link: true
      - surtitle: Surtitle
        title: Quisque eget magna nec nunc scelerisque posuere.
        text: Nulla placerat ipsum pulvinar mauris lacinia, vel consectetur sem ullamcorper. Pellentesque nec nisi nunc.
        ctas:
          - url: /
            text: CTA text
            link: true
      - surtitle: Surtitle
        title: Quisque eget magna nec nunc scelerisque posuere.
        text: Nulla placerat ipsum pulvinar mauris lacinia, vel consectetur sem ullamcorper. Pellentesque nec nisi nunc.
        ctas:
          - url: /
            text: CTA text
            link: true
      - surtitle: Surtitle
        title: Quisque eget magna nec nunc scelerisque posuere.
        text: Nulla placerat ipsum pulvinar mauris lacinia, vel consectetur sem ullamcorper. Pellentesque nec nisi nunc.
        ctas:
          - url: /
            text: CTA text
            link: true
  - type: testimonials
    ui:
      layout: carousel
      grid: container
      carousel:
        params:
          type: loop
          perPage: 3
          arrows: false
          gap: 1.5rem
        responsive:
          - breakpoints: 640
            params:
              perPage: 1
          - breakpoints: 1024
            params:
              perPage: 2
    heading:
      surtitle: Layout carousel / Grid container
      title: Lorem ipsum dolor sit amet
      text: Phasellus tellus purus, pellentesque eu velit vel, faucibus maximus nunc.
    items:
      - quote: Nullam pretium eleifend lectus, at semper nulla egestas a. Praesent condimentum nibh erat, eget interdum nisi auctor eget.
        author:
          title: Aenean commodo
          text: Vivamus non mauris elit
          image:
            src: https://res.cloudinary.com/uncinq/image/upload/v1789480617/christopher-campbell-rDEOVtE7vOs-unsplash_b8tghe.jpg
      - quote: Nullam pretium eleifend lectus, at semper nulla egestas a. Praesent condimentum nibh erat, eget interdum nisi auctor eget.
        author:
          title: Aenean commodo
          text: Vivamus non mauris elit
          image:
            src: https://res.cloudinary.com/uncinq/image/upload/v1789480617/christopher-campbell-rDEOVtE7vOs-unsplash_b8tghe.jpg
      - quote: Nullam pretium eleifend lectus, at semper nulla egestas a. Praesent condimentum nibh erat, eget interdum nisi auctor eget.
        author:
          title: Aenean commodo
          text: Vivamus non mauris elit
          image:
            src: https://res.cloudinary.com/uncinq/image/upload/v1789480617/christopher-campbell-rDEOVtE7vOs-unsplash_b8tghe.jpg
      - quote: Nullam pretium eleifend lectus, at semper nulla egestas a. Praesent condimentum nibh erat, eget interdum nisi auctor eget.
        author:
          title: Aenean commodo
          text: Vivamus non mauris elit
          image:
            src: https://res.cloudinary.com/uncinq/image/upload/v1789480617/christopher-campbell-rDEOVtE7vOs-unsplash_b8tghe.jpg
      - quote: Nullam pretium eleifend lectus, at semper nulla egestas a. Praesent condimentum nibh erat, eget interdum nisi auctor eget.
        author:
          title: Aenean commodo
          text: Vivamus non mauris elit
          image:
            src: https://res.cloudinary.com/uncinq/image/upload/v1789480617/christopher-campbell-rDEOVtE7vOs-unsplash_b8tghe.jpg
  - type: latest
    ui:
      layout: list
      grid: large
      offset: center
    count: 3
    show_more: true
    section: projects
    heading:
      title: Latest projects
      text: Suspendisse sollicitudin dignissim velit quis consequat
  - type: timeline
    ui:
      grid: medium
      offset: center
    heading:
      surtitle: Grid medium / Offset center
      title: Duis nisl odio, blandit vel quam eget
      text: Phasellus tellus purus, pellentesque eu velit vel, faucibus maximus nunc.
    items:
      - surtitle: 2014
        title: Lorem ipsum dolor
        text: Vestibulum ex metus, rhoncus non diam vitae, euismod posuere mi.
      - surtitle: 2016-2019
        title: Aenean commodo
        text: Praesent condimentum nibh erat, eget interdum nisi auctor eget.
      - surtitle: Since 2020
        title: Consectetur adipiscing elit
        text: Duis nisl odio, blandit vel quam eget.
  - type: quote
    ui:
      grid: large
      offset: center
      theme: highlight
    heading:
      surtitle: Grid large / Offset center / Theme highlight
    quote: >-
      Duis nisl odio, blandit vel quam eget, blandit dapibus erat. Nullam pretium eleifend lectus, at semper nulla egestas a.
    author:
      title: Nulla Dapibus
      text: Nunc sollicitudin semper
      image:
        src: https://res.cloudinary.com/uncinq/image/upload/v1789480617/christopher-campbell-rDEOVtE7vOs-unsplash_b8tghe.jpg
  - type: latest
    ui:
      grid: container
      theme: light
    count: 4
    show_more: true
    section: publications
    heading:
      title: Latest publications
  - type: faq
    ui:
      grid: medium
      offset: center
    heading:
      surtitle: Grid medium / Offset center
      title: Maecenas uisque consectetur
      text: Semper urna enim, viverra faucibus tellus bibendum sed
    items:
      - summary: Curabitur scelerisque sollicitudin lobortis?
        text: Vivamus tincidunt malesuada lorem eget sodales. Praesent sit amet risus augue. Aliquam gravida posuere lectus ut volutpat.
      - summary: Curabitur scelerisque sollicitudin lobortis?
        text: Vivamus tincidunt malesuada lorem eget sodales. Praesent sit amet risus augue. Aliquam gravida posuere lectus ut volutpat.
      - summary: Curabitur scelerisque sollicitudin lobortis?
        text: Vivamus tincidunt malesuada lorem eget sodales. Praesent sit amet risus augue. Aliquam gravida posuere lectus ut volutpat.
      - summary: Curabitur scelerisque sollicitudin lobortis?
        text: Vivamus tincidunt malesuada lorem eget sodales. Praesent sit amet risus augue. Aliquam gravida posuere lectus ut volutpat.
  - type: cta
    ui:
      grid: container
      theme: accent
    ctas:
      - blank: false
        url: '#'
        text: Button
      - blank: false
        url: '#'
        text: Second button
    heading:
      surtitle: Grid container / 2 buttons / Theme accent
      title: Nunc sollicitudin semper sapien, at laoreet purus cursus ut.
      text: Duis nisl odio, blandit vel quam eget, blandit dapibus erat.
  - type: newsletter
    ui:
      grid: medium
      offset: center
      align: center
    heading:
      surtitle: Grid medium / Offset center / Align center
      title: Lorem ipsum dolor sit amet
      text: Phasellus tellus purus, pellentesque eu velit vel, faucibus maximus nunc.
    form:
      url: "#"
---
