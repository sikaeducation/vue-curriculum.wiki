Props are variables on a parent component that you want to make available on a child component:

```vue
// ParentComponent.vue
<template>
  <ChildComponent
    :someProp="someState"
    :someOtherProp="someComputedProperty"
    :yetAnotherProp="someMethod"
  />
</template>

<script>
export default {
  name: "ParentComponent",
  data() {
    return { someState: "Hi!" }
  },
  computed: {
    someComputedProperty() {
      return "Yo!"
    },
  },
  methods: {
    someMethod() {
      return "Oi!"
    },
  },
}
</script>
```

```vue
// ChildComponent.vue
<template>
  <p>{{ someProp }}</p>
  <p>{{ someOtherProp }}</p>
  <p>{{ resultOfYetAnotherProp }}</p>
</template>

<script>
export default {
  name: "ChildComponent",
  props: {
    someProp: String,
    someOtherProp: String,
    yetAnotherProp: Function,
  },
  computed: {
    resultOfYetAnotherProp() {
      return this.yetAnotherProp()
    },
  },
</script>
```