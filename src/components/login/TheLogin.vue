<template lang="pug">
article.login
  .login__cont.cont
    h1.login__caption.title {{ $t(desktopUrl === null ? 'caption' : 'desktop-caption') }}
    form.login__form(v-show="desktopUrl === null || (desktopUrl && !busy && !redirected)", @submit.prevent)
      label.login__field
        input.login__input.input-text.text-small(
            type="email",
            :placeholder="$t('mail')",
            v-model="email",
            :required="requiredEmail"
            @blur.once="setRequiredEmail"
          )
      label.login__field
        input.login__input.input-text.text-small(
            type="password",
            :placeholder="$t('password')",
            v-model="password"
            :required="requiredPassword"
            @blur.once="setRequiredPassword"
          )
      label.login__check
        input.login__check-input(type="checkbox", v-model="remember")
        span.login__check-name.text-small {{ $t('remember') }}

      .login__btn-box
        button.login__button.button_accent.text(
          :disabled="busy || redirected",
          @click="sendForm"
        ) {{ $t('login') }}
      //- .login__btn-box.mt-6
      //-   a.login__button.button_accent.text(
      //-     v-if="!isRussian || isTest"
      //-     :href="getGoogleAuthLink()"
      //-   )
      //-     font-awesome-icon.mr-3(:icon="['fab', 'google']")
      //-     |Google Auth
      .login__link-box
        router-link.login__link.link_blue.text-small(:to="{ name: 'ResetPassword'}") {{ $t('recovery') }}
    span.login__or.title {{ $t('or') }}
    .login__btn-box
      router-link.login__button.button_accent.text.fw_bold(:to="{ name: 'Registration'}") {{ $t('registration') }}
</template>

<script lang="ts">
import "@/assets/styles/imports/login.sass";
import { Component, Inject, Prop, Vue } from "vue-property-decorator";
import { Route } from "vue-router";
import api from "@/api";
import storage from "@/storage";
import { vxm } from "@/vuex";

declare global {
  interface Window {
    gapi: any;
  }
}

@Component
export default class TheLogin extends Vue {
  @Prop({ type: Object, default: {} }) readonly prevPage!: Route;
  @Inject({ default: null }) readonly initialAuthentication!: {
    fullPath: string; used: boolean; result: Promise<boolean>;
  } | null;

  busy = false;
  redirected = false;

  get desktopUrl(): string | null {
    const keys = ["state", "code_challenge", "code_challenge_method", "redirect_uri"];
    const query = this.$route.query;
    if (!keys.some(key => key in query)) return null;
    const params = new URLSearchParams();
    for (const key of keys) {
      const value = query[key];
      if (typeof value !== "string" || !value.trim()) return "";
      params.set(key, value);
    }
    if (query.code_challenge_method !== "S256" || !process.env.VUE_APP_API_URL) return "";
    return process.env.VUE_APP_API_URL.replace(/\/$/, "") + "/api/Desktop/Login?" + params;
  }

  email = "";
  requiredEmail = false;
  password = "";
  requiredPassword = false;
  remember = false;

  async sendForm() {
    if (this.busy || this.redirected || this.desktopUrl === "") return;
    if (!this.email.length) return this.setRequiredEmail();
    if (!this.password.length) return this.setRequiredPassword();
    const route = this.$route;
    this.busy = true;
    try {
      await api.authorize.login(this.email, this.password, this.remember);
      if (this.redirected || this.$route !== route) return;
      await api.authorize.getUser();
      const isAuth = await api.authorize.isAuthenticated(this.desktopUrl !== null);
      if (this.redirected || this.$route !== route) return;
      vxm.user.setUserIsAuth(isAuth);
      if (this.desktopUrl !== null && isAuth !== true) throw new Error("Not authenticated");
      await this.redirect();
    } catch (error) {
      if (!this.redirected && this.$route === route && this.desktopUrl !== null)
        this.openErrorModal(String(this.$t("desktop-error")));
      console.log(error);
      return;
    } finally {
      this.busy = false;
    }
  }
  setRequiredEmail() {
    this.requiredEmail = true;
  }

  setRequiredPassword() {
    this.requiredPassword = true;
  }

  isRussian() {
    return window.location.host.split(".").includes("ru");
  }

  isTest() {
    return window.location.host.split(".").includes("test");
  }

  async redirect() {
    if (this.redirected) return;
    if (this.desktopUrl !== null) {
      if (!this.desktopUrl) return this.openErrorModal(String(this.$t("desktop-error")));
      this.redirected = true;
      window.location.replace(this.desktopUrl);
      return;
    }
    const storagePrevPage = storage.pageFromLogin;
    if (storagePrevPage) {
      storage.pageFromLogin = null;
      return await this.$router.push(storagePrevPage.fullPath);
    }
    if (!this.prevPage.name)
      return await this.$router.push({
        name: "Home",
      });
    if (this.prevPage.name === "Prices")
      return await this.$router.push({
        name: "Prices",
      });
    if (this.prevPage.name === "ManualOrder")
      return await this.$router.push({
        name: "ManualOrder",
      });
    if (this.prevPage.name === "Stock")
      return await this.$router.push({
        name: "Stock",
        params: { id: this.prevPage.params.id },
      });
    await this.$router.push({ name: "Home" });
  }

  openErrorModal(text: string) {
    this.$emit("error", text);
  }

  getGoogleAuthLink() {
    const urlSearchParams = new URLSearchParams({
      provider: "Google",
      successRegUrl:
        window.location.origin + "/profile?" + "msg-success=login-success",
      successUrl: window.location.origin + "?" + "msg-success=login-success",
      failureUrl: window.location.href + "?" + "msg-error=login-error",
    });
    const url =
      "https://api.mmcflash.ru:8888/api/Account/ExternalLogin?" +
      urlSearchParams;
    return url;
  }

  async mounted() {
    if (this.desktopUrl !== null) {
      if (!this.desktopUrl) return this.openErrorModal(String(this.$t("desktop-error")));
      const route = this.$route;
      const initial = this.initialAuthentication;
      const reuse = initial && !initial.used && initial.fullPath === route.fullPath;
      if (reuse && initial) initial.used = true;
      this.busy = true;
      try {
        const isAuth = await (reuse && initial ? initial.result : api.authorize.isAuthenticated(true));
        if (isAuth === true && this.$route === route) await this.redirect();
      } catch (error) {
        if (!this.redirected && this.$route === route)
          this.openErrorModal(String(this.$t("desktop-error")));
      } finally {
        this.busy = false;
      }
      return;
    }
    if (vxm.user.userIsAuth) this.$router.replace({ name: "Home" });
  }

  beforeDestroy() {
    this.redirected = true;
  }
}
</script>

<i18n>
{
  "ru": {
    "caption": "Вход в систему",
    "desktop-caption": "Вход в приложение MMC Flash",
    "desktop-error": "Не удалось войти. Попробуйте ещё раз или начните вход заново из приложения MMC Flash.",
    "mail": "Электронная почта",
    "password": "Пароль",
    "remember": "Запомнить меня?",
    "login": "Войти",
    "recovery": "Забыли пароль?",
    "or": "или",
    "registration": "Регистрация"
  },
  "en": {
    "caption": "Log in",
    "desktop-caption": "Sign in to MMC Flash",
    "desktop-error": "Could not sign in. Try again or start signing in again from the MMC Flash app.",
    "mail": "E-mail",
    "password": "Password",
    "remember": "Remember me?",
    "login": "Log in",
    "recovery": "Forgot your password?",
    "or": "or",
    "registration": "Register"

  }
}
</i18n>
