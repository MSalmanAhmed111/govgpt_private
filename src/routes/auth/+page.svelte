<script>
	import logo from '$lib/assets/logo.png';
	import { toast } from 'svelte-sonner';
	import { onMount, getContext, tick } from 'svelte';
	import { goto } from '$app/navigation';
	import { page } from '$app/stores';
  
	import { getBackendConfig } from '$lib/apis';
	import { ldapUserSignIn, getSessionUser, userSignIn, userSignUp } from '$lib/apis/auths';
  
	import { WEBUI_API_BASE_URL, WEBUI_BASE_URL } from '$lib/constants';
	import { WEBUI_NAME, config, user, socket } from '$lib/stores';
  
	import { generateInitialsImage } from '$lib/utils';
  
	import Spinner from '$lib/components/common/Spinner.svelte';
	import OnBoarding from '$lib/components/OnBoarding.svelte';
  
	const i18n = getContext('i18n');
  
	// ── State ────────────────────────────────────────────────────────────────
	let loaded = false;
	// start in LDAP if enabled, otherwise standard sign-in
	let mode = $config?.features.enable_ldap ? 'ldap' : 'signin';
  
	let name = '';
	let email = '';
	let password = '';
	let ldapUsername = '';
  
	let onboarding = false;
  
	// ── Helpers ──────────────────────────────────────────────────────────────
	const querystringValue = (key) => {
	  const params = new URLSearchParams(window.location.search);
	  return params.get(key);
	};
  
	const setSessionUser = async (sessionUser) => {
	  if (!sessionUser) return;
  
	  toast.success($i18n.t(`You're now logged in.`));
	  if (sessionUser.token) localStorage.token = sessionUser.token;
  
	  $socket.emit('user-join', { auth: { token: sessionUser.token } });
	  await user.set(sessionUser);
	  await config.set(await getBackendConfig());
  
	  const redirectPath = querystringValue('redirect') || '/';
	  goto(redirectPath);
	};
  
	const validateCaptcha = () => {
		const response = window.grecaptcha?.getResponse();
		if (!response) {
			toast.error($i18n.t('Please complete the reCAPTCHA verification'));
			return false;
		}
		return true;
	};
  
	const signInHandler = async () => {
	  if (!validateCaptcha()) return;
	  const sessionUser = await userSignIn(email, password).catch((err) => {
		toast.error(`${err}`);
		return null;
	  });
	  await setSessionUser(sessionUser);
	};
  
	const signUpHandler = async () => {
	  if (!validateCaptcha()) return;
	  const sessionUser = await userSignUp(
		name,
		email,
		password,
		generateInitialsImage(name)
	  ).catch((err) => {
		toast.error(`${err}`);
		return null;
	  });
	  await setSessionUser(sessionUser);
	};
  
	const ldapSignInHandler = async () => {
	  if (!validateCaptcha()) return;
	  const sessionUser = await ldapUserSignIn(ldapUsername, password).catch((err) => {
		toast.error(`${err}`);
		return null;
	  });
	  await setSessionUser(sessionUser);
	};
  
	const submitHandler = async () => {
	  if (mode === 'ldap') await ldapSignInHandler();
	  else if (mode === 'signin') await signInHandler();
	  else await signUpHandler();
	};
  
	const checkOauthCallback = async () => {
	  const hash = $page.url.hash?.substring(1);
	  if (!hash) return;
  
	  const params = new URLSearchParams(hash);
	  const token = params.get('token');
	  if (!token) return;
  
	  const sessionUser = await getSessionUser(token).catch((err) => {
		toast.error(`${err}`);
		return null;
	  });
	  if (!sessionUser) return;
  
	  localStorage.token = token;
	  await setSessionUser(sessionUser);
	};
  
	async function setLogoImage() {
	  await tick();
	  const logo = document.getElementById('logo');
	  if (!logo) return;
  
	  const isDark = document.documentElement.classList.contains('dark');
	//   if (isDark) {
	// 	const img = new Image();
	// 	img.src = '/static/favicon-dark.png';
	// 	img.onload = () => {
	// 	  logo.src = '/static/favicon-dark.png';
	// 	  logo.style.filter = '';
	// 	};
	// 	img.onerror = () => {
	// 	  logo.style.filter = 'invert(1)';
	// 	};
	//   }
	}
  
	onMount(async () => {
	  if ($user !== undefined) {
		const redirectPath = querystringValue('redirect') || '/';
		return goto(redirectPath);
	  }
  
	  await checkOauthCallback();
	  loaded = true;
	  setLogoImage();
  
	  if (($config?.features.auth_trusted_header ?? false) || $config?.features.auth === false) {
		await signInHandler();
	  } else {
		onboarding = $config?.onboarding ?? false;
	  }
	});
  </script>
  
  <svelte:head>
	<title>{`${$WEBUI_NAME}`}</title>
	<script src="https://www.google.com/recaptcha/api.js" async defer></script>
  </svelte:head>
  
  <OnBoarding
	bind:show={onboarding}
	getStartedHandler={() => {
	  onboarding = false;
	  mode = $config?.features.enable_ldap ? 'ldap' : 'signup';
	}}
  />
  
  {#if loaded}
	<div class="bg-[#212121] text-white min-h-screen flex items-center justify-center">
	  <div class="w-full max-w-md mx-auto p-8 space-y-6">
		<!-- Logo + Glow -->
		<div class="flex flex-col items-center">
		  <div
			
		  >
		  <img class="w-60 h-60" id="logo" src={logo} alt="GovGPT logo"  />

		  </div>
		  <h1 class="mt-6 text-3xl font-semibold">
			{#if onboarding}
			  {$i18n.t(`Get started with {{WEBUI_NAME}}`, { WEBUI_NAME: $WEBUI_NAME })}
			{:else if mode === 'ldap'}
			  {$i18n.t(`Sign in to {{WEBUI_NAME}} with LDAP`, { WEBUI_NAME: $WEBUI_NAME })}
			{:else if mode === 'signin'}
			  Welcome back
			{:else}
			  {$i18n.t(`Sign up to {{WEBUI_NAME}}`, { WEBUI_NAME: $WEBUI_NAME })}
			{/if}
		  </h1>
		</div>
  
		<!-- Form -->
		<form class="space-y-4" on:submit|preventDefault={submitHandler}>
		  {#if mode === 'signup'}
			<input
			  type="text"
			  bind:value={name}
			  required
			  placeholder={$i18n.t('Enter Your Full Name')}
			  class="w-full px-4 py-3 bg-transparent border border-gray-600 rounded
					 text-white placeholder-gray-400 focus:outline-none focus:border-blue-400 transition"
			/>
		  {/if}
  
		  {#if mode === 'ldap'}
			<input
			  type="text"
			  bind:value={ldapUsername}
			  required
			  placeholder={$i18n.t('Enter Your Username')}
			  class="w-full px-4 py-3 bg-transparent border border-gray-600 rounded
					 text-white placeholder-gray-400 focus:outline-none focus:border-blue-400 transition"
			/>
		  {:else}
			<input
			  type="email"
			  bind:value={email}
			  required
			  placeholder="Email address"
			  class="w-full px-4 py-3 bg-transparent border border-gray-600 rounded
					 text-white placeholder-gray-400 focus:outline-none focus:border-blue-400 transition"
			/>
		  {/if}
  
		  <input
			type="password"
			bind:value={password}
			required
			placeholder={$i18n.t('Enter Your Password')}
			class="w-full px-4 py-3 bg-transparent border border-gray-600 rounded
				   text-white placeholder-gray-400 focus:outline-none focus:border-blue-400 transition"
		  />
  
		  <button
			type="submit"
			class="w-full py-3 rounded-xl font-medium text-white
				   bg-gradient-to-r from-[#334EF7] to-[#ABFFFF] hover:opacity-90 transition"
		  >
			{mode === 'ldap'
			  ? $i18n.t('Authenticate')
			  : mode === 'signin'
				? 'Continue'
				: ($config?.onboarding ?? false)
				  ? $i18n.t('Create Admin Account')
				  : $i18n.t('Create Account')}
		  </button>
		</form>
  
		<!-- Mode toggle and Sign-up link -->
		<div class="flex justify-between text-sm text-gray-400">
		  {#if $config?.features.enable_signup && mode === 'signin' && !onboarding}
			<div>
			  Don't have an account?
			  <button class="underline ml-1" on:click={() => (mode = 'signup')}>
				Sign up
			  </button>
			</div>
		  {/if}
  
		  {#if $config?.features.enable_ldap && $config?.features.enable_login_form}
			<button class="underline" on:click={() => {
			  mode = mode === 'ldap'
				? ($config?.onboarding ?? false ? 'signup' : 'signin')
				: 'ldap';
			}}>
			  {mode === 'ldap'
				? $i18n.t('Continue with Email')
				: $i18n.t('Continue with LDAP')}
			</button>
		  {/if}
		</div>
  
		<!-- OAuth providers -->
		{#if Object.keys($config?.oauth?.providers ?? {}).length > 0}
		  <div class="flex items-center justify-center space-x-2 text-gray-400">
			<hr class="flex-1 h-px bg-gray-700/50" />
			<span>or</span>
			<hr class="flex-1 h-px bg-gray-700/50" />
		  </div>
  
		  <div class="space-y-2">
			{#if $config.oauth.providers.google}
			  <button
				class="w-full flex items-center justify-center px-4 py-3 rounded-full border border-gray-600
					   hover:bg-gray-700/10 transition"
				on:click={() => window.location.href = `${WEBUI_BASE_URL}/oauth/google/login`}
			  >
				<!-- Google SVG... -->
				Continue with Google
			  </button>
			{/if}
  
			{#if $config.oauth.providers.microsoft}
			  <button
				class="w-full flex items-center justify-center px-4 py-3 rounded-full border border-gray-600
					   hover:bg-gray-700/10 transition"
				on:click={() => window.location.href = `${WEBUI_BASE_URL}/oauth/microsoft/login`}
			  >
				Continue with Microsoft
			  </button>
			{/if}
  
			{#if $config.oauth.providers.github}
			  <button
				class="w-full flex items-center justify-center px-4 py-3 rounded-full border border-gray-600
					   hover:bg-gray-700/10 transition"
				on:click={() => window.location.href = `${WEBUI_BASE_URL}/oauth/github/login`}
			  >
				Continue with GitHub
			  </button>
			{/if}
  
			{#if $config.oauth.providers.oidc}
			  <button
				class="w-full flex items-center justify-center px-4 py-3 rounded-full border border-gray-600
					   hover:bg-gray-700/10 transition"
				on:click={() => window.location.href = `${WEBUI_BASE_URL}/oauth/oidc/login`}
			  >
				Continue with SSO
			  </button>
			{/if}
		  </div>
		{/if}
  
		<!-- reCAPTCHA -->
		<div class="mt-6 flex justify-center">
		  <div class="g-recaptcha" data-sitekey="6LeQTTgrAAAAAF8kiobA_CxnPl8aFEo4kaPIJMQ6"></div>
		</div>
	  </div>
	</div>
  {/if}
  