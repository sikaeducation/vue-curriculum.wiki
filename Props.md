Props are variables on a parent component that you want to make available on a child component. You can pass in simple values (like strings and booleans), complex values (like objects), and even functions.

```vue
// ParentComponent.vue
<template>
  <ChildComponent
    :someProp="someState"                 <!-- Name on the left is what the prop will be called in the child -->
    :someOtherProp="someComputedProperty" <!-- Name on the right is what it's called in the parent -->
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

There are two legal syntaxes for passing props into a component:

```vue
<SomeComponent v-bind:someProp="someState" />
<SomeComponent :someProp="someState" />
```

There is no difference between them, and you should always use the shorter syntax.

## Common Patterns

### Aliasing Long Property Lookups

```vue
<script>
export default {
  props: {
    someObject: Object,
  },
  computed: {
    someProperty() {
      return this.someObject.someDeep.nested.property
    },
  },
}
</script>
```

## Look Out

Some common mistakes with props:

### Saving Props in State

There's no need to save props into state:

```vue
<script>
export default {
  props: {
    someProp: String,
  }
  data() {
    return {
      someState: this.someProp // Don't do this!
    }
  },
}
</script>
```

### Mutating Props

Use your props, but never modify them. Change them at their source by bubbling up events. You can also make derivative properties with computed properties.

```vue
<script>
export default {
  props: {
    someProp: String,
  },
  methods: {
    mutateSomeProp() {
      this.someProp = "Some other string" // Don't do this!
      this.$emit("updateSomeProp", "Some other string") // Do this instead
    },
  },
}
</script>
```