<script setup>
import VCatalog from './components/VCatalog.vue'
</script>
<template>
  <div class="flex min-h-screen flex-col justify-between">
    <div class="mx-auto mb-25 w-full max-w-[1440px] px-6">
      <nav class="border-b border-slate-200 py-3">
        <div class="flex flex-wrap items-center justify-between gap-6">
          <div class="flex items-center gap-3">
            <img
              src="/logo.svg"
              alt="Behoof"
            />
            <p class="text-sm">
              Лучшие цены <br />
              в интернет-магазинах
            </p>
          </div>
          <ul class="flex flex-wrap gap-6">
            <li>
              <a href="#" class="flex items-center gap-3">
                <span
                  class="rounded-xl bg-slate-100 p-3.5 transition hover:bg-slate-200"
                >
                  <img src="/cart-icon.svg" alt="" />
                </span>
                Корзина
              </a>
            </li>
            <li>
              <a href="#" class="flex items-center gap-3">
                <span
                  class="rounded-xl bg-slate-100 p-3.5 transition hover:bg-slate-200"
                >
                  <img src="/like-outline.svg" alt="" />
                </span>
                Избранное
              </a>
            </li>
            <li>
              <a href="#" class="flex items-center gap-3">
                <span
                  class="rounded-xl bg-slate-100 p-3.5 transition hover:bg-slate-200"
                >
                  <img src="/orders-icon.svg" alt="" />
                </span>
                Заказы
              </a>
            </li>
          </ul>
        </div>
      </nav>
      <v-catalog />
    </div>
    <footer class="bg-slate-100 p-6">
      <div class="text-center text-slate-500">
        Copyright © 2023 Behoof, Inc.
        Все права защищены
      </div>
    </footer>
  </div>
</template>



