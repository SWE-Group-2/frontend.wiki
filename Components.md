## Why Components?
In components, we can define the state of the view and events (emits) that can/will occur on it. For example, on the view internship page, we would have state being internship data and events/emit being the loading of the internship when the user clicks onto the page. This allows us to test components and their state after certain events occur.


## Example: Login Component
Consider the Login component. First off, we want to define the state and events for the page. For the login page, this involes
1. The user-inputted username
2. The user-inputted password
3. The event that occurs upon submission of the username and password, i.e., the login event.
To this end, in the `Login.vue` component, we define an interface and export a function that returns a usable page with blank state.

```vue
// Login.vue

<script lang="ts">
import { Ref } from "vue";

// The 'format' of the state, so to speak.
export interface LoginPageState {
  username: Ref<string>;
  password: Ref<string>;
  submit: () => Promise<void>;
}

// A function that returns the state / a usable page
export function useLoginPage(): LoginPageState {
  const username = ref<string>("");
  const password = ref<string>("");

  // Implementation to match the interface
  async function submit() {
    const userLoginInfo = {
      username: username.value,
      password: password.value,
    };
    
    // Call the login method in User service
    const response = await loginUser(userLoginInfo);
    
    // If we got access token, set up and redirect to internships.
    if (response.status === 200) {
      setAuthToken(response["access_token"]);
      await router.push("/internships");
    }
  }

  return {
    username,
    password,
    submit,
  };
}
</script>
```
In `LoginView.vue`, we'll mirror this, defining props and emits that can occur in the view.
```vue
<script setup lang="ts">

// Define the props (properties) of the view, matching Login.vue.
defineProps<{
  username: string;
  password: string;
}>();

// Define the emits (events) of the view, matching Login.vue.
defineEmits<{
  (e: "submit"): void;
}>();

</script>
<template>
  <div class="item-center">
    <div class="login-box align-center">
      <h1 class="h1-text">LOGIN</h1>
      <form @submit.prevent="$emit('submit')">  <!-- On form submission, we will emit the 'submit' event -->
        <div class="input-group">
          <!-- Set the username prop as value for the username input -->
          <input
            id="username"
            :value="username"  
            class="input-text"
            type="text"
            placeholder="username"
            required
          />
        </div>
        <div class="input-group">
          <!-- Set the password prop as value for the password input -->
          <input
            id="password"
            :value="password"
            class="input-text"
            type="password"
            placeholder="password"
            required
          />
        </div>
        <button type="submit">Submit</button>
      </form>
    </div>
  </div>
</template>
<style scoped>
/* Import styles */
@import "@/components/login/Login.css";
</style>
```
Now we need merely include this view in the `Login.vue` component.
```vue
<script lang="ts">
// ... interface and useLoginPage
</script>
<script setup lang="ts">
import LoginView from "@/components/login/LoginView.vue";

// Instantiate new component
const loginPage = useLoginPage();
</script>
<template>
  <!-- Render new login view with props/emits from loginPage -->
  <LoginView
    v-model:username="loginPage.username.value"
    v-model:password="loginPage.password.value"
    @submit="loginPage.submit"
  ></LoginView>
</template>
```
Thus, we see that when the submit button is clicked in `LoginView.vue`, the `submit` emit will call the passed `loginPage.submit` in `Login.vue`.
### Emits with Parameters
Naturally, it is possible for emits to be functions that require parameters. See `ViewInternship.vue` / `ViewInternshipView.vue` for an example of this.