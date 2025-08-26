
<template>
  <div class="container" style="width: 100%; height: 100%;">
    hello
    <ClientOnly>
      <FormioForm src="https://forms.adra.cloud/dev-izqkgkcykheahzj/invoices"></FormioForm>
    </ClientOnly>

  </div>
  
</template>
<script setup lang="ts">
import {Form as FormioForm} from '@formio/vue';
import {Formio} from '@formio/vue';

import premium from '@formio/premium'
Formio.license = ''
Formio.use(premium)

</script>

<style >
@import url('https://cdn.jsdelivr.net/npm/bootstrap/dist/css/bootstrap.min.css');
@import url('https://cdn.jsdelivr.net/npm/bootstrap-icons/font/bootstrap-icons.css');
@import url('https://cdn.form.io/js/formio.form.min.css');

</style>