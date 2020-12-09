[Official Vue docs on 2-way binding](https://v3.vuejs.org/guide/forms.html)

Most props in Vue are bound in one direction only- a change in the source is reflected in the destination:

```vue
<template>
  <p>{{ counter }}</p>
  <button @click="() => data += 1">Increment</button>
</template>

<script>
export default {
  data() {
    return {
      counter: 1
    }
  }
}
</script>
```

Any time `counter` is changed, the value in the `<p>` tag updates and that's the single source of truth for what the counter currently is.

With form inputs however, we usually want the binding to go both ways: A change in the state is reflected in the input, *and* a change in the input is reflected in state. In Vue, we do this with the `v-model` property:

```vue
<template>
  <form>
    <input v-model="searchTerm" />
  </form>
</template>

<script>
export default {
  data() {
    return {
      searchTerm: ""
    }
  }
}
</script>
```

Now, the state can be changed from either direction. This is a shorthand for binding the value of the input to state and updating the state on the `change` event.