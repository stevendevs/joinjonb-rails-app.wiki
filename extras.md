# 


```
<% flash.each do |type, message| %>
  <% alert_type = case type
       when "notice" then "success"
       when "alert" then "error"
       when "warning" then "warning"
       when "info" then "info"
       else "info"
     end %>
  <%= render "shared/alert", type: alert_type, message: message %>
<% end %>

```




```

<!-- Success Alert -->
<div class="flex items-center p-4 mb-4 bg-green-100 border-l-4 border-green-500 rounded-standard dark:bg-green-900/30 dark:border-green-500">
  <svg class="w-5 h-5 text-green-500 mr-3" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
    <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"></path>
  </svg>
  <div>
    <span class="font-medium text-green-700 dark:text-green-400">Success!</span>
    <p class="text-sm text-green-600 dark:text-green-300">Your account has been created successfully.</p>
  </div>
  <button class="ml-auto text-green-500 hover:text-green-700">
    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
    </svg>
  </button>
</div>

<!-- Error Alert -->
<div class="flex items-center p-4 mb-4 bg-red-100 border-l-4 border-red-500 rounded-standard dark:bg-red-900/30 dark:border-red-500 animate-move-down">
  <svg class="w-5 h-5 text-red-500 mr-3" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
    <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7 4a1 1 0 11-2 0 1 1 0 012 0zm-1-9a1 1 0 00-1 1v4a1 1 0 102 0V6a1 1 0 00-1-1z" clip-rule="evenodd"></path>
  </svg>
  <div>
    <span class="font-medium text-red-700 dark:text-red-400">Error!</span>
    <p class="text-sm text-red-600 dark:text-red-300">There was a problem with your submission.</p>
  </div>
  <button class="ml-auto text-red-500 hover:text-red-700">
    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
    </svg>
  </button>
</div>

<!-- Warning Alert (using amarillo-mostaza) -->
<div class="flex items-center p-4 mb-4 bg-amarillo-mostaza/20 border-l-4 border-amarillo-mostaza rounded-standard dark:bg-amarillo-mostaza/10 dark:border-amarillo-mostaza">
  <svg class="w-5 h-5 text-amber-600 mr-3" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
    <path fill-rule="evenodd" d="M8.257 3.099c.765-1.36 2.722-1.36 3.486 0l5.58 9.92c.75 1.334-.213 2.98-1.742 2.98H4.42c-1.53 0-2.493-1.646-1.743-2.98l5.58-9.92zM11 13a1 1 0 11-2 0 1 1 0 012 0zm-1-8a1 1 0 00-1 1v3a1 1 0 002 0V6a1 1 0 00-1-1z" clip-rule="evenodd"></path>
  </svg>
  <div>
    <span class="font-medium text-amber-700 dark:text-amber-400">Warning!</span>
    <p class="text-sm text-amber-600 dark:text-amber-300">Your password will expire in 3 days.</p>
  </div>
  <button class="ml-auto text-amber-500 hover:text-amber-700">
    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
    </svg>
  </button>
</div>

<!-- Info Alert (using blue-sky) -->
<div class="flex items-center p-4 mb-4 bg-blue-sky-DEFAULT/10 border-l-4 border-blue-sky-DEFAULT rounded-standard dark:bg-blue-sky-DEFAULT/20 dark:border-blue-sky-light">
  <svg class="w-5 h-5 text-blue-sky-DEFAULT mr-3" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
    <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zm-1 9a1 1 0 01-1-1v-4a1 1 0 112 0v4a1 1 0 01-1 1z" clip-rule="evenodd"></path>
  </svg>
  <div>
    <span class="font-medium text-blue-sky-DEFAULT dark:text-blue-sky-light">Information!</span>
    <p class="text-sm text-blue-600 dark:text-blue-300">Your profile has been updated.</p>
  </div>
  <button class="ml-auto text-blue-sky-DEFAULT hover:text-blue-700">
    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
    </svg>
  </button>
</div>

<!-- Custom Pink Alert (using onlypink) -->
<div class="flex items-center p-4 mb-4 bg-onlypink/20 border-l-4 border-onlypink rounded-complete dark:bg-onlypink/10 dark:border-onlypink-dark shadow-md">
  <svg class="w-5 h-5 text-pink-600 mr-3" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
    <path fill-rule="evenodd" d="M3.172 5.172a4 4 0 015.656 0L10 6.343l1.172-1.171a4 4 0 115.656 5.656L10 17.657l-6.828-6.829a4 4 0 010-5.656z" clip-rule="evenodd"></path>
  </svg>
  <div>
    <span class="font-medium text-pink-700 dark:text-pink-400">Thank you!</span>
    <p class="text-sm text-pink-600 dark:text-pink-300">Your feedback has been received.</p>
  </div>
  <button class="ml-auto text-pink-500 hover:text-pink-700">
    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
    </svg>
  </button>
</div>

<!-- Floating Alert with Animation -->
<div class="fixed bottom-4 right-4 flex items-center p-4 bg-white dark:bg-primary-dark border-l-4 border-blue-sky-DEFAULT rounded-standard shadow-lg animate-move-down">
  <svg class="w-5 h-5 text-blue-sky-DEFAULT mr-3" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
    <path d="M10 2a6 6 0 00-6 6v3.586l-.707.707A1 1 0 004 14h12a1 1 0 00.707-1.707L16 11.586V8a6 6 0 00-6-6zM10 18a3 3 0 01-3-3h6a3 3 0 01-3 3z"></path>
  </svg>
  <div>
    <span class="font-medium text-gray-800 dark:text-white">Notification</span>
    <p class="text-sm text-gray-600 dark:text-gray-300">You have a new message.</p>
  </div>
  <button class="ml-auto text-gray-500 hover:text-gray-700 dark:text-gray-400 dark:hover:text-gray-200">
    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
    </svg>
  </button>
</div>



```
# Potafolio 


```

 <body class="min-h-screen p-6">
    <div class="grid grid-cols-1 lg:grid-cols-[400px_1fr] gap-8">
      <!-- Left Sidebar -->
      <div class="space-y-8">
        <!-- Profile Header -->
        <div class="flex items-center gap-4">
          <img src="/placeholder.svg" alt="Profile" width="60" height="60" class="rounded-full" />
          <div>
            <h1 class="text-2xl font-mono">TONY B.</h1>
            <p class="text-gray-400">PRODUCT DESIGNER</p>
          </div>
        </div>

        <!-- Bio -->
        <div class="space-y-6">
          <p class="text-gray-300 text-lg leading-relaxed">
            I specialize in crafting visually striking and user-friendly digital experiences. With a passion for blending
            aesthetics and functionality, I bring ideas to life, creating innovative solutions in the dynamic world of web
            design.
          </p>
          <button class="border border-white text-white rounded-full px-4 py-2 hover:bg-white hover:text-black transition">More about Me</button>
        </div>

        <!-- Social Links -->
        <div class="space-y-4">
          <div class="flex gap-4">
            <a href="#" class="p-2 hover:bg-gray-800 rounded-full">
              <img src="/twitter-icon.svg" alt="Twitter" class="w-5 h-5" />
            </a>
            <a href="#" class="p-2 hover:bg-gray-800 rounded-full">
              <img src="/linkedin-icon.svg" alt="LinkedIn" class="w-5 h-5" />
            </a>
            <a href="#" class="p-2 hover:bg-gray-800 rounded-full">
              <img src="/youtube-icon.svg" alt="YouTube" class="w-5 h-5" />
            </a>
          </div>
          <div class="text-gray-400 text-sm">
            <p>© by UIhub in Framer</p>
            <div class="flex gap-4">
              <a href="#" class="hover:text-white">Licensing</a>
              <a href="#" class="hover:text-white">404</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Right Content -->
      <div class="space-y-8">
        <!-- Mobile Menu -->
        <div class="flex justify-end lg:hidden">
          <button class="p-2 hover:bg-gray-800 rounded-full">
            <svg class="w-6 h-6" fill="none" stroke="currentColor"><path d="M4 6h16M4 12h16M4 18h16"/></svg>
          </button>
        </div>

        <!-- Projects -->
        <section>
          <div class="flex justify-between items-center mb-4">
            <h2 class="text-2xl font-mono">My Projects</h2>
            <button class="hover:underline">→</button>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="relative aspect-square bg-gray-900 rounded-lg overflow-hidden">
              <img src="/placeholder.svg" alt="Project 1" class="object-cover w-full h-full" />
            </div>
            <div class="relative aspect-square bg-gray-900 rounded-lg overflow-hidden">
              <img src="/placeholder.svg" alt="Project 2" class="object-cover w-full h-full" />
            </div>
            <div class="relative aspect-square bg-gray-900 rounded-lg overflow-hidden">
              <img src="/placeholder.svg" alt="Project 3" class="object-cover w-full h-full" />
            </div>
          </div>
        </section>

        <!-- Stack -->
        <section class="bg-blue-600 rounded-xl p-6">
          <div class="flex justify-between items-center mb-4">
            <h2 class="text-2xl font-mono">My Stack</h2>
            <button class="text-white hover:underline">→</button>
          </div>
          <div class="flex gap-4">
            <div class="w-12 h-12 bg-white rounded-xl"></div>
            <div class="w-12 h-12 bg-white rounded-xl"></div>
            <div class="w-12 h-12 bg-white rounded-xl"></div>
            <div class="w-12 h-12 bg-white rounded-xl"></div>
            <div class="w-12 h-12 bg-white rounded-xl"></div>
          </div>
        </section>

        <!-- Contact and Clients -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Contact -->
          <section class="relative overflow-hidden rounded-xl bg-gradient-to-br from-gray-900 to-gray-800 p-6">
            <h2 class="text-2xl font-mono mb-4">Contact</h2>
            <button class="absolute right-4 top-4 hover:underline">→</button>
          </section>

          <!-- Happy Clients -->
          <section class="bg-gray-900 rounded-xl p-6">
            <div class="flex items-center gap-2 mb-2">
              <!-- Star Icons -->
              <svg class="w-5 h-5 text-yellow-400 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921..."/></svg>
              <svg class="w-5 h-5 text-yellow-400 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921..."/></svg>
              <svg class="w-5 h-5 text-yellow-400 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921..."/></svg>
              <svg class="w-5 h-5 text-yellow-400 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921..."/></svg>
              <svg class="w-5 h-5 text-yellow-400 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921..."/></svg>
            </div>
            <h3 class="text-4xl font-bold mb-4">100%</h3>
            <p class="text-gray-400">Happy Clients</p>
            <div class="flex -space-x-2 mt-4">
              <img src="/placeholder.svg" alt="Client 1" class="w-10 h-10 rounded-full border-2 border-gray-900" />
              <img src="/placeholder.svg" alt="Client 2" class="w-10 h-10 rounded-full border-2 border-gray-900" />
              <img src="/placeholder.svg" alt="Client 3" class="w-10 h-10 rounded-full border-2 border-gray-900" />
            </div>
          </section>
        </div>
      </div>
    </div>
  </body>
```

# Navbar 



```






<nav data-controller="mobile-menu"  class="fixed top-0 w-full bg-joinjob-yellow flex flex-col sm:flex-row justify-between items-stretch h-auto sm:h-14 px-3 py-2 sm:py-0  z-10 shadow-lg ">
  <!-- Logo + Toggle -->
  <div class="flex justify-between items-center w-full sm:w-auto border-b sm:border-b-0 sm:border-r border-white/40 pb-2 sm:pb-0 sm:pr-3 mb-2 sm:mb-0">
    <%= link_to root_path, class: "text-xl sm:text-2xl font-black text-white/80 hover:text-white transition-colors" do %>
      <h1>JoinJob</h1>
    <% end %>

    <button data-mobile-menu-target="toggle" data-action="click->mobile-menu#toggleMenu" class="sm:hidden text-white/80 hover:text-white ">
      <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
      </svg>
    </button>
  </div>

  <!-- Menu principal -->
  <div data-mobile-menu-target="menu" id="mobile-menu"
       class="hidden sm:flex flex-col sm:flex-row items-stretch space-y-3 sm:space-y-0 sm:space-x-4 w-full sm:w-auto">
    
    <!-- Search -->
    <% if current_user && current_user.has_role?(:admin) %>
      <div class="w-full sm:w-auto sm:flex sm:items-center">
        <%= search_form_for @ransack_courses, as: :courses_search, url: courses_path, class: "flex" do |f| %>
          <div class="flex w-full sm:w-auto">
            <%= f.search_field :title_cont, 
                placeholder: 'Find a course', 
                autocomplete: :off,
                class: "flex-1 sm:w-64 px-3 py-2 text-sm border border-white/30 rounded-l-lg bg-white/10 text-white placeholder-white/70 focus:outline-none focus:ring-2 focus:ring-white/50 focus:border-transparent" %>
            <%= f.submit 'Search', 
                class: "px-4 py-2 text-sm font-medium text-yellow-600 bg-white rounded-r-lg hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-white/50 transition-colors cursor-pointer" %>
          </div>
        <% end %>
      </div>
    <% end %>

    <!-- Dropdown -->
    <div class="sm:flex sm:items-center ">
      <% items = [
        ["JOINJOB", root_path],
        ["COURSES", courses_path],
        ["OPTIONS", edit_user_registration_path],
        ["USERS", users_path],
        ["MAP", explore_path],
        ["ACTIVITY", pages_activity_path]
      ].compact %>

      <%= select_tag :navigation,
          options_for_select(items, request.path),
          onchange: "Turbo.visit(this.value)",
          data: { turbo_frame: :main },
          class: "bg-yellow-500 text-white font-medium text-sm focus:outline-none focus:ring-2 focus:ring-white/50 rounded-full px-2 py-1 cursor-pointer shadow-md  sm:w-full  md:w-full " %>
    </div>

    <!-- User Actions -->
    <div class="sm:flex sm:items-center">
      <% if user_signed_in? %>
        <%= link_to 'Sign out',
            destroy_user_session_path,
            data: { turbo_method: :delete },
            class: "text-white bg-red-600 hover:bg-red-700 rounded-full font-medium text-sm px-4 sm:px-5 py-2 sm:py-2.5 text-center transition-colors shadow-md hover:shadow-lg" %>
      <% else %>
        <%= link_to 'Sign in',
            new_user_session_path,
            class: "text-yellow-600 bg-white hover:bg-gray-100 rounded-full font-medium text-sm px-4 sm:px-5 py-2 sm:py-2.5 text-center transition-colors shadow-md hover:shadow-lg" %>
      <% end %>
    </div>
  </div>
</nav>
```

import { cn } from "@/lib/utils"
import { Button } from "@/components/ui/button"
import { Card, CardContent } from "@/components/ui/card"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"

export function LoginForm({ className, ...props }: React.ComponentProps<"div">) {
  return (
    <div className={cn("flex flex-col gap-6", className)} {...props}>
      <Card className="overflow-hidden">
        <CardContent className="grid p-0 md:grid-cols-2">
          <form className="p-6 md:p-8">
            <div className="flex flex-col gap-6">
              <div className="flex flex-col items-center text-center">
                <h1 className="text-2xl font-bold">Welcome back</h1>
                <p className="text-balance text-muted-foreground">Login to your Acme Inc account</p>
              </div>
              <div className="grid gap-2">
                <Label htmlFor="email">Email</Label>
                <Input id="email" type="email" placeholder="m@example.com" required />
              </div>
              <div className="grid gap-2">
                <div className="flex items-center">
                  <Label htmlFor="password">Password</Label>
                  <a href="#" className="ml-auto text-sm underline-offset-2 hover:underline">
                    Forgot your password?
                  </a>
                </div>
                <Input id="password" type="password" required />
              </div>
              <Button type="submit" className="w-full">
                Login
              </Button>
              <div className="relative text-center text-sm after:absolute after:inset-0 after:top-1/2 after:z-0 after:flex after:items-center after:border-t after:border-border">
                <span className="relative z-10 bg-background px-2 text-muted-foreground">Or continue with</span>
              </div>
              <div className="grid grid-cols-3 gap-4">
                <Button variant="outline" className="w-full">
                  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                    <path
                      d="M12.152 6.896c-.948 0-2.415-1.078-3.96-1.04-2.04.027-3.91 1.183-4.961 3.014-2.117 3.675-.546 9.103 1.519 12.09 1.013 1.454 2.208 3.09 3.792 3.039 1.52-.065 2.09-.987 3.935-.987 1.831 0 2.35.987 3.96.948 1.637-.026 2.676-1.48 3.676-2.948 1.156-1.688 1.636-3.325 1.662-3.415-.039-.013-3.182-1.221-3.22-4.857-.026-3.04 2.48-4.494 2.597-4.559-1.429-2.09-3.623-2.324-4.39-2.376-2-.156-3.675 1.09-4.61 1.09zM15.53 3.83c.843-1.012 1.4-2.427 1.245-3.83-1.207.052-2.662.805-3.532 1.818-.78.896-1.454 2.338-1.273 3.714 1.338.104 2.715-.688 3.559-1.701"
                      fill="currentColor"
                    />
                  </svg>
                  <span className="sr-only">Login with Apple</span>
                </Button>
                <Button variant="outline" className="w-full">
                  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                    <path
                      d="M12.48 10.92v3.28h7.84c-.24 1.84-.853 3.187-1.787 4.133-1.147 1.147-2.933 2.4-6.053 2.4-4.827 0-8.6-3.893-8.6-8.72s3.773-8.72 8.6-8.72c2.6 0 4.507 1.027 5.907 2.347l2.307-2.307C18.747 1.44 16.133 0 12.48 0 5.867 0 .307 5.387.307 12s5.56 12 12.173 12c3.573 0 6.267-1.173 8.373-3.36 2.16-2.16 2.84-5.213 2.84-7.667 0-.76-.053-1.467-.173-2.053H12.48z"
                      fill="currentColor"
                    />
                  </svg>
                  <span className="sr-only">Login with Google</span>
                </Button>
                <Button variant="outline" className="w-full">
                  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                    <path
                      d="M6.915 4.03c-1.968 0-3.683 1.28-4.871 3.113C.704 9.208 0 11.883 0 14.449c0 .706.07 1.369.21 1.973a6.624 6.624 0 0 0 .265.86 5.297 5.297 0 0 0 .371.761c.696 1.159 1.818 1.927 3.593 1.927 1.497 0 2.633-.671 3.965-2.444.76-1.012 1.144-1.626 2.663-4.32l.756-1.339.186-.325c.061.1.121.196.183.3l2.152 3.595c.724 1.21 1.665 2.556 2.47 3.314 1.046.987 1.992 1.22 3.06 1.22 1.075 0 1.876-.355 2.455-.843a3.743 3.743 0 0 0 .81-.973c.542-.939.861-2.127.861-3.745 0-2.72-.681-5.357-2.084-7.45-1.282-1.912-2.957-2.93-4.716-2.93-1.047 0-2.088.467-3.053 1.308-.652.57-1.257 1.29-1.82 2.05-.69-.875-1.335-1.547-1.958-2.056-1.182-.966-2.315-1.303-3.454-1.303zm10.16 2.053c1.147 0 2.188.758 2.992 1.999 1.132 1.748 1.647 4.195 1.647 6.4 0 1.548-.368 2.9-1.839 2.9-.58 0-1.027-.23-1.664-1.004-.496-.601-1.343-1.878-2.832-4.358l-.617-1.028a44.908 44.908 0 0 0-1.255-1.98c.07-.109.141-.224.211-.327 1.12-1.667 2.118-2.602 3.358-2.602zm-10.201.553c1.265 0 2.058.791 2.675 1.446.307.327.737.871 1.234 1.579l-1.02 1.566c-.757 1.163-1.882 3.017-2.837 4.338-1.191 1.649-1.81 1.817-2.486 1.817-.524 0-1.038-.237-1.383-.794-.263-.426-.464-1.13-.464-2.046 0-2.221.63-4.535 1.66-6.088.454-.687.964-1.226 1.533-1.533a2.264 2.264 0 0 1 1.088-.285z"
                      fill="currentColor"
                    />
                  </svg>
                  <span className="sr-only">Login with Meta</span>
                </Button>
              </div>
              <div className="text-center text-sm">
                Don&apos;t have an account?{" "}
                <a href="#" className="underline underline-offset-4">
                  Sign up
                </a>
              </div>
            </div>
          </form>
          <div className="relative hidden bg-muted md:block">
            <img
              src="/placeholder.svg"
              alt="Image"
              className="absolute inset-0 h-full w-full object-cover dark:brightness-[0.2] dark:grayscale"
            />
          </div>
        </CardContent>
      </Card>
      <div className="text-balance text-center text-xs text-muted-foreground [&_a]:underline [&_a]:underline-offset-4 hover:[&_a]:text-primary">
        By clicking continue, you agree to our <a href="#">Terms of Service</a> and <a href="#">Privacy Policy</a>.
      </div>
    </div>
  )
}

```
```
<nav  class="fixed top-0 w-full bg-joinjob-yellow flex flex-col sm:flex-row justify-between items-stretch h-auto sm:h-14 px-3 py-2 sm:py-0  z-10 shadow-lg ">

<div class="w-full h-14 flex justify-start pl-15 items-center border-r border-white/50  "> 
   <%= link_to root_path, class: "text-xl sm:text-2xl font-black text-white/80 hover:text-white transition-colors" do %>
     <h1>JoinJob</h1>
   <% end %>
</div>

<div class="w-full h-14 flex justify-center items-center "> 

<!-- Search -->
<% if current_user && current_user.has_role?(:admin) %>
  <div class="w-full sm:w-auto sm:flex sm:items-center">
    <%= search_form_for @ransack_courses, as: :courses_search, url: courses_path, class: "flex" do |f| %>
      <div class="flex w-full sm:w-auto">
        <%= f.search_field :title_cont, 
            placeholder: 'Find a course', 
            autocomplete: :off,
            class: "flex-1 sm:w-64 px-3 py-2 text-sm border border-white/30 rounded-l-lg bg-white/10 text-white placeholder-white/70 focus:outline-none focus:ring-2 focus:ring-white/50 focus:border-transparent" %>
        <%= f.submit 'Search', 
            class: "px-4 py-2 text-sm font-medium text-yellow-600 bg-white rounded-r-lg hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-white/50 transition-colors cursor-pointer" %>
      </div>
    <% end %>
  </div>
<% end %>

</div>
<div class="w-full h-14 flex justify-end pr-15 items-center border-l border-white/50 space-x-5"> 

<!-- Dropdown -->
<div class="sm:flex sm:items-center ">
  <% items = [
    ["JOINJOB", root_path],
    ["COURSES", courses_path],
    ["OPTIONS", edit_user_registration_path],
    ["USERS", users_path],
    ["MAP", explore_path],
    ["ACTIVITY", pages_activity_path],
    ["LESSONS", lessons_path]
  ].compact %>

  <%= select_tag :navigation,
      options_for_select(items, request.path),
      onchange: "Turbo.visit(this.value)",
      data: { turbo_frame: :main },
      class: "bg-yellow-500 min-w-40 sm:w-20 text-white font-medium text-sm focus:outline-none focus:ring-2 focus:ring-white/50 rounded-full px-2 py-1 cursor-pointer shadow-md  sm:w-full  md:w-full " %>
</div>

<!-- User Actions -->
<div class="sm:flex sm:items-center">
  <% if user_signed_in? %>
    <%= link_to 'Sign out',
        destroy_user_session_path,
        data: { turbo_method: :delete },
        class: "text-white bg-red-600 hover:bg-red-700 rounded-full font-medium text-sm px-4 sm:px-5 py-2 sm:py-2.5 text-center transition-colors shadow-md hover:shadow-lg" %>
  <% else %>
    <%= link_to 'Sign in',
        new_user_session_path,
        class: "text-yellow-600 bg-white hover:bg-gray-100 rounded-full font-medium text-sm px-4 sm:px-5 py-2 sm:py-2.5 text-center transition-colors shadow-md hover:shadow-lg" %>
  <% end %>
</div>


</div>

</nav>


```









```



<nav  class="fixed top-60 w-full bg-joinjob-yellow flex flex-col sm:flex-row justify-between items-stretch h-auto sm:h-14 px-3 py-2 sm:py-0  z-10 shadow-lg ">

<div class="w-full h-14 flex justify-start pl-15 items-center border-r border-white/50  "> 
   <%= link_to root_path, class: "text-xl sm:text-2xl font-black text-white/80 hover:text-white transition-colors" do %>
     <h1>JoinJob</h1>
   <% end %>
</div>

<div class="w-full h-14 flex justify-center items-center "> 

<!-- Search -->
<% if current_user && current_user.has_role?(:admin) %>
  <div class="w-full sm:w-auto sm:flex sm:items-center">
    <%= search_form_for @ransack_courses, as: :courses_search, url: courses_path, class: "flex" do |f| %>
      <div class="flex w-full sm:w-auto">
        <%= f.search_field :title_cont, 
            placeholder: 'Find a course', 
            autocomplete: :off,
            class: "flex-1 sm:w-64 px-3 py-2 text-sm border border-white/30 rounded-l-lg bg-white/10 text-white placeholder-white/70 focus:outline-none focus:ring-2 focus:ring-white/50 focus:border-transparent" %>
        <%= f.submit 'Search', 
            class: "px-4 py-2 text-sm font-medium text-yellow-600 bg-white rounded-r-lg hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-white/50 transition-colors cursor-pointer" %>
      </div>
    <% end %>
  </div>
<% end %>

</div>
<div class="w-full h-14 flex justify-end pr-15 items-center border-l border-white/50 space-x-5"> 

<!-- Dropdown -->
<div class="sm:flex sm:items-center ">
  <% items = [
    ["JOINJOB", root_path],
    ["COURSES", courses_path],
    ["OPTIONS", edit_user_registration_path],
    ["USERS", users_path],
    ["MAP", explore_path],
    ["ACTIVITY", pages_activity_path],
    ["LESSONS", lessons_path]
  ].compact %>

  <%= select_tag :navigation,
      options_for_select(items, request.path),
      onchange: "Turbo.visit(this.value)",
      data: { turbo_frame: :main },
      class: "bg-yellow-500 min-w-40 sm:w-20 text-white font-medium text-sm focus:outline-none focus:ring-2 focus:ring-white/50 rounded-full px-2 py-1 cursor-pointer shadow-md  sm:w-full  md:w-full " %>
</div>

<!-- User Actions -->
<div class="sm:flex sm:items-center">
  <% if user_signed_in? %>
    <%= link_to 'Sign out',
        destroy_user_session_path,
        data: { turbo_method: :delete },
        class: "text-white bg-red-600 hover:bg-red-700 rounded-full font-medium text-sm px-4 sm:px-5 py-2 sm:py-2.5 text-center transition-colors shadow-md hover:shadow-lg" %>
  <% else %>
    <%= link_to 'Sign in',
        new_user_session_path,
        class: "text-yellow-600 bg-white hover:bg-gray-100 rounded-full font-medium text-sm px-4 sm:px-5 py-2 sm:py-2.5 text-center transition-colors shadow-md hover:shadow-lg" %>
  <% end %>
</div>


</div>

</nav>

```
register 
```


<div class="min-h-screen bg-base-200 flex flex-col lg:flex-row pt-16 md:pt-0">
  <!-- Columna izquierda vacía -->
  <div class="hidden lg:flex lg:w-1/3"></div>

  <!-- Columna central con el texto -->
  <div class="w-full lg:w-1/3 flex items-center justify-center p-6 order-1 lg:order-2">
    <div class="text-center lg:text-left">
      <h1 class="text-5xl font-bold">Register now!</h1>
    </div>
  </div>

  <!-- Columna derecha con el formulario -->
  <div class="w-full lg:w-1/3 flex items-center flex-col justify-center p-6 order-2 lg:order-1 bg-base-200">
    <div class="card bg-base-200 w-full max-w-sm shadow-2xl">
      <%= render "shared/frame_tab" %>

      <div class="card-body">
        <%= simple_form_for(resource, as: resource_name, url: registration_path(resource_name), html: { class: "w-full space-y-6" }) do |f| %>

          <!-- Email -->
          <div>
            <label for="user_email" class="block text-sm font-medium text-gray-900">Email</label>
            <%= f.input_field :email,
                required: true,
                autofocus: true,
                class: "mt-2 block w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm shadow-sm focus:border-indigo-600 focus:outline-none focus:ring-1 focus:ring-indigo-600",
                placeholder: "Email",
                autocomplete: "email" %>
          </div>

          <!-- Password -->
          <div>
            <label for="user_password" class="block text-sm font-medium text-gray-900">Password</label>
            <%= f.input_field :password,
                required: true,
                class: "mt-2 block w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm shadow-sm focus:border-indigo-600 focus:outline-none focus:ring-1 focus:ring-indigo-600",
                placeholder: "Password",
                autocomplete: "new-password" %>
            <% if @minimum_password_length %>
              <p class="mt-1 text-xs text-gray-500"><%= @minimum_password_length %> characters minimum</p>
            <% end %>
          </div>

          <!-- Confirm Password -->
          <div>
            <label for="user_password_confirmation" class="block text-sm font-medium text-gray-900">Confirm Password</label>
            <%= f.input_field :password_confirmation,
                required: true,
                class: "mt-2 block w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm shadow-sm focus:border-indigo-600 focus:outline-none focus:ring-1 focus:ring-indigo-600",
                placeholder: "Confirm Password",
                autocomplete: "new-password" %>
          </div>

          <!-- Submit -->
          <div>
            <%= f.button :submit, "Sign up", class: "w-full inline-flex justify-center rounded-md bg-indigo-600 px-4 py-2 text-sm font-semibold text-white shadow-sm hover:bg-indigo-700 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600" %>
          </div>

        <% end %>

        <div class="mt-4 text-center text-sm">
          <p class="text-gray-600">
            Already have an account?
            <%= link_to "Log in", new_session_path(resource_name), class: "text-indigo-600 hover:underline" %>
          </p>
        </div>

      </div>
    </div>
  </div>
</div>







```

session


```
<div class="min-h-screen bg-base-200 flex flex-col lg:flex-row pt-16 md:pt-0">
  <!-- Columna izquierda vacía -->
  <div class="hidden lg:flex lg:w-1/3"></div>

  <!-- Columna central con el texto -->
  <div class="w-full lg:w-1/3 flex items-center justify-center p-6 order-1 lg:order-2">
    <div class="text-center lg:text-left">
      <h1 class="text-5xl font-bold">Login now!</h1>
    </div>
  </div>

  <!-- Columna derecha con el formulario -->
  <div class="w-full lg:w-1/3 flex items-center flex-col justify-center p-6 order-2 lg:order-1  bg-base-200">
    <div class="card  bg-base-200 w-full max-w-sm shadow-2xl">
      <%= render "shared/frame_tab" %>

      <div class="card-body">
      <%= simple_form_for(resource, as: resource_name, url: session_path(resource_name), html: { class: "w-full space-y-6" }) do |f| %>
        <!-- Email -->
        <div>
          <label for="user_email" class="block text-sm font-medium text-gray-900">Email</label>
          <%= f.input_field :email,
              required: false,
              autofocus: true,
              class: "mt-2 block w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm shadow-sm focus:border-indigo-600 focus:outline-none focus:ring-1 focus:ring-indigo-600",
              placeholder: "Email",
              autocomplete: "email" %>
        </div>
      
        <!-- Password -->
        <div>
          <label for="user_password" class="block text-sm font-medium text-gray-900">Password</label>
          <%= f.input_field :password,
              required: false,
              class: "mt-2 block w-full rounded-md border border-gray-300 bg-white px-3 py-2 text-sm shadow-sm focus:border-indigo-600 focus:outline-none focus:ring-1 focus:ring-indigo-600",
              placeholder: "Password",
              autocomplete: "current-password" %>
        </div>
      
        <!-- Remember Me -->
        <% if devise_mapping.rememberable? %>
          <div class="flex items-center gap-x-2">
            <%= f.check_box :remember_me, id: "remember_me", class: "h-4 w-4 text-indigo-600 border-gray-300 rounded" %>
            <label for="remember_me" class="text-sm font-medium text-gray-700">Remember me</label>
          </div>
        <% end %>
      
        <!-- Forgot password -->
        <div class="text-right">
          <a href="<%= new_password_path(resource_name) %>" class="text-sm text-indigo-600 hover:underline">Forgot password?</a>
        </div>
      
        <!-- Submit -->
        <div>
          <%= f.button :submit, "Login", class: "w-full inline-flex justify-center rounded-md bg-indigo-600 px-4 py-2 text-sm font-semibold text-white shadow-sm hover:bg-indigo-700 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600" %>
        </div>
      <% end %>
      
      </div>
    </div>
  </div>
</div>



```





