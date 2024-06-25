<script>
import {useAuthenticationStore} from "../services/authentication.store.js";
import {SignUpRequest} from "../model/sign-up-request.js";

export default {
  name: "sign-up",
  data() {
    return {
      authenticationStore: useAuthenticationStore(),
      username: '',
      password: '',
    }
  },
  methods: {
    onSignUp() {
      console.log(`Username: ${this.username}, Password: ${this.password}`); // Imprime los valores de los inputs
      let signUpRequest = new SignUpRequest(this.username, this.password);
      this.authenticationStore.signUp(signUpRequest, this.$router);
    }
  }
}
</script>

<template>
  <div>
    <h3>Sign Up</h3>
    <p class="p-fluid mb-5">Please enter the required fields information to sign up.</p>
  </div>
  <div>
    <form @submit.prevent="onSignUp">
      <div class="field mt-5">
        <pv-float-label>
          <label for="username">Username</label>
          <pv-input-text id="username" v-model="username" :class="{ 'p-invalid': !username }" required/>
          <small v-if="!username" class="p-invalid">Username is required</small>
        </pv-float-label>
      </div>
      <div class="field mt-5">
        <pv-float-label>
          <label for="password">Password</label>
          <pv-input-text id="password" v-model="password" :class="{ 'p-invalid': !password }" required type="password" autocomplete="current-password"/>          <small v-if="!password" class="p-invalid">Password is required</small>
        </pv-float-label>
      </div>
      <div class="field mt-5">
        <pv-button type="submit">Sign Up</pv-button>
      </div>
    </form>
  </div>
</template>

<style scoped>

</style>