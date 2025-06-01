# Create static pages 

```


/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  darkMode: "class",
  theme: {
    borderRadius: {
      "extra-rounded": "1.5rem", // Borde redondeado personalizado
      complete: "16px",
      standard: "8px",
    },
    extend: {
      fontFamily: {
        poppins: ["Poppins", "sans-serif"],
      },
      colors: {
        "amarillo-mostaza": {
          DEFAULT: "#FFD700",
          dark: "#D6E2F1",
          light: "#D6E2F1",
        },
        "blue-sky": {
          DEFAULT: "#2563EB", // Color personalizado para blue-sky
          light: "#4F94FF", // Tono más claro (ajusta este valor según sea necesario)
        },
        "primary-light": {
          DEFAULT: "#ffffff",
          dark: "#ffffff",
          light: "#ffffff",
        },
        "secundary-light": {
          DEFAULT: "#f2f2f2",
          dark: "#f2f2f2",
          light: "#f2f2f2",
        },
        "tertiary-light": {
          DEFAULT: "#e0e0e0",
          dark: "#bfbfbf",
          light: "#e0e0e0",
        },
        "primary-dark": {
          DEFAULT: "#21252b",
          dark: "#282c34",
          light: "#282c34",
        },
        "secundary-dark": {
          DEFAULT: "#282c34",
          dark: "#191919",
          light: "#f8f8f8",
        },
        "tertiary-dark": {
          DEFAULT: "#404754",
          dark: "#191919",
          light: "#f8f8f8",
        },
        footer: {
          DEFAULT: "#424242",
          dark: "#1a1a1a",
          light: "#d1d1d1", // Añadido un color más claro para el modo claro
        },
        onlypink: {
          DEFAULT: "#FFB6C1", // Color rosado pastel
          dark: "#FF9AA2", // Tono más oscuro (ajusta según sea necesario)
          light: "#FFC3D0", // Tono más claro (ajusta según sea necesario)
        },
      },

      keyframes: {
        "move-down": {
          "0%": { transform: "translateY(-100%)" },
          "100%": { transform: "translateY(0)" },
        },
      },
      animation: {
        "move-down": "move-down 1s ease-in-out",
      },
    },
  },
  plugins: [],
};
```




# Create static pages 

```
rails g controller home index
```

```
Rails.application.routes.draw do
  get 'home/index'
  root 'home#index'
end
```

# gem simple_form - better way to work with forms

So now we want to add our first scaffold.

It is going to be a course table with two fields, a title and a description.

But before this, we want to first add a gem called Simple Form.

Basically, it is going to make all our forms look really fine for bootstrap.

```
gem 'simple_form'
```
So let's open this gem.

And let's install it.
```
rails generate simple_form:install
```
So we are opening gem simple form in gem file as usual, adding it bundle.
```
bundle install
```
And we are going to run this command for bootstrap that we are already using.

So as you see, it has created a couple of initializers and they're going to be used for our scaffolding

in the future.

We're going to see much more of how this is used with our forms.


# 21.add a Course table 


Okay, so now we're going to finally scaffold our courses, but first we'll add everything to GitHub.

So git add.

Okay, now let's run the scaffold.

I have it already prepared somewhere.

So now we're running the scaffold.

```
 rails g scaffold Course title description:text
```



And now let's migrate it to the database.

So rake db migrate.

```
rails db:migrate
```


So it has been done.

And now let's also add a link to the courses.

So let it be something like link to.

Link to courses and it'll be a book and we'll write courses and we'll also edit a class.


```
  <h1 class="font-bold text-4xl">Home#index</h1>
  <%= link_to "Courses", courses_path %>
```






Won't be a button.

Success button.

Okay, let's run the server.

It is compiling.

Okay, so we've got the link to our course and here we will have the list of our courses.

Oh, we can make the table look better.

We will just open the views.

So course index, dot table.

It's already much better.

And now we are going to try creating a course.

So title description.

Okay, it works.

And now we will add some validation.

So we go to Cosby and we will add validation for presence so that we cannot create a course with blank

fields like this.

So we will add these basic validations.

And of us.

Okay, so now when we create a new course, we will get.

Okay body?

Yes, because we are not using body.

We are using description.

We'll restart.

```
class Course < ApplicationRecord
validates :title, presence: true
validates :description, presence: true, length: {:minimum => 5}
def to_s
title
end
end

```


Okay.

Now it gives us the errors.

So we need at least five characters for description, and it works with created our first scaffold.

# 23. action_text - rich text editor

The next thing that we are going to do is add some rich text editing for our descriptions.

For this we are going to use the tricks.

Text editor It looks like this with some rich text features and we are going to use action text in Ruby

on Rails for this.

It is pre-installed with tricks editor in Rails six.

So how are we going to do this?

Basically we go to the console and type in the command to install action text.


```
rails action_text:install

```
Let's see what it gives us.

Okay.

So it also gives us two migrations one for action text and one for active storage that is used for it.

So now we're going to Application.js.

We see that tricks and action text are already installed automatically.

If we go to action texts.

And add this line to import tricks.

And now we go to our Cosby

and type in his rich text for description.

Okay.

And the next thing that we're going to do is in our views.

So in our form, we're going to add the following views.

We're going to use HTML to handle.

Okay.

Instead of the description.

And it is f dot.

So let's try restarting our server.

Oh, but before this we are going to run the migration rate DB migrate with these two new tables.

And Rails server.

Okay.

It is not content.

It is description.

It's compiling.

Okay.

Now, for some reason, it didn't work from the first time.

Let's see.

And it is so because I forgot to include the action text in the application dot CSS file.

So let's run it once again.

Refresh.

So it got compiled and we see that we can add a beautiful title.

And any kind of description with any kind of content.

So let's try modifying it.

Let's try something else.

That was not a valid link.

So let's create the course.

We see that it works.

So that's how action text works.

Basically, you get it installed and it works really well with any kind of fields that you want to make

a rich text area.
























# Faker 

```

bundle add faker 
```



en seed.rb 

```

require 'faker'

30.times do
  Course.create!(
    title: Faker::Educator.course_name,
    description: Faker::TvShows::GameOfThrones.quote
  )
end


```

en la consola 
```
rails db:seed

```


# Count courses

en index.html.erb
```
  <h1 class="font-bold text-4xl py-4">Courses: <%= @courses.count %></h1>
```
# Hotwire LiveReload

```
  <h1 class="font-bold text-4xl py-4">Courses: <%= @courses.count %></h1>
```




# Devise



```
 bundle add devise
```


```


 rails generate devise:install

```
```


 rails g devise User


```

```
  before_action :authenticate_user!

```

```
 rails db:migrate

```


# Navbar 


```
   <%=  render "layouts/navbar" %>
```


```

    <p class="notice"><%= notice %></p>
    <p class="alert"><%= alert %></p>
```

```
 <% if current_user %>
  <div class="flex items-center space-x-4 bg-sky-400">
    <span class="text-gray-700 font-medium"><%= current_user.email %></span>
    <%= link_to 'Account settings', edit_user_registration_path, class: "text-blue-600 hover:underline" %>
    <%= link_to 'Sign out', destroy_user_session_path, method: :delete, class: "text-red-600 hover:underline" %>
  </div>
<% else %>
  <div class="flex items-center space-x-4">
    <%= link_to 'Sign Up', new_user_registration_path, class: "text-green-600 hover:underline" %>
    <%= link_to 'Log In', new_user_session_path, class: "text-blue-600 hover:underline" %>
  </div>
<% end %>

```

# Asociation 



```
 rails g migration AddUserToCourses user:belongs_to

```

```
 rails g migration AddUserToCourses user:belongs_to 
```

```
require 'faker'

30.times do
  Course.create!(
    title: Faker::Educator.course_name,
    description: Faker::TvShows::GameOfThrones.quote,
    user: User.first
  )
end

```




```
 rails g migration AddUserToCourses user:belongs_to 
```




```
require 'faker'

# Crear un usuario para asignarle los cursos
user = User.create!(
  email: "admin@example.com",
  password: "password123",
  password_confirmation: "password123"
)

# Crear 30 cursos con ese usuario
30.times do
  Course.create!(
    title: Faker::Educator.course_name,
    description: Faker::TvShows::GameOfThrones.quote,
    user_id: user.id
  )
end
```


```
rails db:drop db:create db:migrate db:seed 
```
```
rails db:drop db:create db:migrate db:seed 
```


relationship user-courses
```

class User < ApplicationRecord
  has_many :courses


  def to_s 
    email
  end
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :validatable
end

```
```
class Course < ApplicationRecord
  belongs_to :user
    has_rich_text :description
    validates :title, presence: true
    validates :description, presence: true, length: {:minimum => 5}
       def to_s
         title
       end
 end
    
```

```

  # POST /courses or /courses.json
  def create
    @course = Course.new(course_params)
    @course.user = current_user

```





```


<% content_for :title, "Courses" %>

<div class="flex flex-col w-full"> 




<div class="flex justify-between items-center mb-4">
<h1 class="font-bold text-4xl text-center">Courses: <%= @courses.count %></h1>
<%= link_to "New course", new_course_path, class: "rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white block font-medium" %>
</div>
<div class="w-full h-screen overflow-x-auto rounded-box border border-base-content/5 bg-base-100 p-5">
  <% if notice.present? %>
    <p class="py-2 px-3 bg-green-50 mb-5 text-green-500 font-medium rounded-md inline-block" id="notice">
      <%= notice %>
    </p>
  <% end %>


  <% if @courses.any? %>
    <table class="table w-full">
      <!-- Table Head -->
      <thead>
        <tr>
          <th></th>
          <th>Name</th>
          <th>Description</th>
          <th>user_id</th>
          <th class="text-center">Actions</th>
        </tr>
      </thead>
      <!-- Table Body -->
      <tbody>
        <% @courses.each_with_index do |course, index| %>
          <tr>
            <th><%= course.id %></th>
            <td><%= course.title %></td>
            <td><%= course.description  %></td>
            <td><%= course.user  %></td>
            <td>
              <div class="flex flex-col sm:flex-row gap-2 justify-center items-center">
                <%= link_to "Show", course, class: "text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 font-medium" %>
                <%= link_to "Edit", edit_course_path(course), class: "text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 font-medium" %>
                <%= button_to "Destroy", course, method: :delete, class: "rounded-md px-3.5 py-2.5 text-white bg-red-600 hover:bg-red-500 font-medium cursor-pointer", data: { turbo_confirm: "Are you sure?" } %>
              </div>
            </td>
          </tr>
        <% end %>
      </tbody>
    </table>
  <% else %>
    <p class="text-center my-10">No courses found.</p>
  <% end %>
</div>
</div>

```

# 29. design for notification messages
`app\views\layouts\_messages.html.erb`

```

<% if notice.present? %>
  <div role="alert" class="alert alert-info fixed top-20 right-5 z-50 shadow-lg w-auto max-w-md">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="h-6 w-6 shrink-0 stroke-current">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
    </svg>
    <span><%= notice %></span>
  </div>
<% end %>

<% if alert.present? %>
  <div role="alert" class="alert alert-error fixed top-20 right-5 z-50 shadow-lg w-auto max-w-md">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="h-6 w-6 shrink-0 stroke-current">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
    </svg>
    <span><%= alert %></span>
  </div>
<% end %>
```
```
  <%=  render "layouts/messages" %>
```

# 30. adding a functional navbar


```
<div class="navbar bg-base-100 shadow-sm">
  <div class="flex-1 flex space-x-4">
    <a class="btn btn-ghost text-xl">JoinJob</a>
    
<div class="form-control">
<div class="input-group flex space-x-2">
  <input type="text" placeholder="Search…" class="input input-bordered" />
  <button class="btn btn-ghost btn-circle">
    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none"
      viewBox="0 0 24 24" stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
        d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
    </svg>
  </button>
</div>
</div>

  </div>

  <div class="flex-none">
    <!-- Carrito -->
    <div class="dropdown dropdown-end">
      <div tabindex="0" role="button" class="btn btn-ghost btn-circle">
        <div class="indicator">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
          <span class="badge badge-sm indicator-item">8</span>
        </div>
      </div>
      <div tabindex="0" class="card card-compact dropdown-content bg-base-100 z-1 mt-3 w-52 shadow">
        <div class="card-body">
          <span class="text-lg font-bold">8 Items</span>
          <span class="text-info">Subtotal: $999</span>
          <div class="card-actions">
            <button class="btn btn-primary btn-block">View cart</button>
          </div>
        </div>
      </div>
    </div>

    <!-- Perfil -->
    <div class="dropdown dropdown-end">
      <div tabindex="0" role="button" class="btn btn-ghost btn-circle avatar">
        <div class="w-10 rounded-full">
          <img alt="User avatar"
            src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" />
        </div>
      </div>
      <ul tabindex="0"
        class="menu menu-sm dropdown-content bg-base-100 rounded-box z-1 mt-3 w-52 p-2 shadow">
        <% if current_user %>
          <li class="px-4 py-2 text-gray-700 font-medium border-b"><%= current_user.email %></li>
          <li><%= link_to 'Account settings', edit_user_registration_path, class: "hover:text-blue-600" %></li>
          <li><%= link_to 'Sign out', destroy_user_session_path, data: { turbo_method: :delete }, class: "hover:text-red-600" %></li>
        <% else %>
          <li><%= link_to 'Sign Up', new_user_registration_path, class: "hover:text-green-600" %></li>
          <li><%= link_to 'Log In', new_user_session_path, class: "hover:text-blue-600" %></li>
        <% end %>
      </ul>
    </div>
  </div>
</div>

```


`31. search field in navbar`



```
  # GET /courses or /courses.json
  def index
    if params[:title]
      @courses = Course.where('title ILIKE ?', "%#{params[:title]}%") #case-insensitive
    else
      @courses = Course.all
    end
  end


```




```

    <div class="form-inline my-2 my-lg-0">
    <%= form_tag(courses_path, method: :get, class: "input-group") do %>
      <%= text_field_tag :title, params[:title], autocomplete: 'off', placeholder: "Search courses", class: 'form-control form-control-sm' %>
      <div class="input-group-append ml-2">
        <button type="submit" class="btn btn-sm btn-primary">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
              d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
        </button>
      </div>
    <% end %>
  </div>

```

# 32. styling courses and home index


```

<div id="<%= dom_id course %>" class="card bg-base-100 shadow-sm border border-base-content/5 dark:border-white/10 dark:bg-neutral text-neutral-content w-full sm:w-auto my-5">
  <div class="card-body space-y-2">

    <!-- Título como enlace -->
    <h2 class="card-title text-neutral dark:text-white">
      <%= link_to course.title, course_path(course), class: "hover:underline" %>
    </h2>

    <!-- Descripción -->
    <p class="text-neutral-content dark:text-gray-300"><%= course.description %></p>

    <!-- Metadata opcional -->
    <p class="text-xs text-gray-400">Created by: <%= course.user %></p>
    <p class="text-xs text-gray-400">Created at: <%= course.created_at.strftime("%b %d, %Y") if course.respond_to?(:created_at) %></p>

    <!-- Acciones -->
    <div class="card-actions justify-end mt-4">

      <%= link_to "Edit", edit_course_path(course), class: "btn btn-sm bg-yellow-100 hover:bg-yellow-200 text-yellow-800 dark:bg-yellow-700 dark:hover:bg-yellow-600 dark:text-white" %>
      <%= button_to "Destroy", course, method: :delete, data: { turbo_confirm: "Are you sure?" }, class: "btn btn-sm bg-red-600 hover:bg-red-500 text-white dark:bg-red-700 dark:hover:bg-red-600" %>
    </div>
    
  </div>
</div>


```



```
<% content_for :title, "Showing course" %>

<div class="md:w-2/3 w-full">
 <%= link_to "Courses", courses_path, class: "w-full sm:w-auto text-center mt-2 sm:mt-0 sm:ml-2 rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <h1 class="font-bold text-4xl">Showing course</h1>

  <%= render @course %>

  <%= link_to "Edit this course", edit_course_path(@course), class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <%= link_to "Back to courses", courses_path, class: "w-full sm:w-auto text-center mt-2 sm:mt-0 sm:ml-2 rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <%= button_to "Destroy this course", @course, method: :delete, form_class: "sm:inline-block mt-2 sm:mt-0 sm:ml-2", class: "w-full rounded-md px-3.5 py-2.5 text-white bg-red-600 hover:bg-red-500 font-medium cursor-pointer", data: { turbo_confirm: "Are you sure?" } %>
</div>

```

```

<div id="<%= dom_id course %>" class="card bg-base-100 shadow-sm border border-base-content/5 dark:border-white/10 dark:bg-neutral text-neutral-content w-full sm:w-auto my-5">
  <div class="card-body space-y-2">

    <!-- Título como enlace -->
    <h2 class="card-title text-neutral dark:text-white">
      <%= link_to course.title, course_path(course), class: "hover:underline" %>
    </h2>

    <!-- Descripción -->
    <p class="text-neutral-content dark:text-gray-300"><%= course.description %></p>

    <!-- Metadata opcional -->
    <p class="text-xs text-gray-400">Created by: <%= course.user %></p>
    <p class="text-xs text-gray-400">Created at: <%= course.created_at.strftime("%b %d, %Y") if course.respond_to?(:created_at) %></p>

    <!-- Acciones -->
    <div class="card-actions justify-end mt-4">

      <%= link_to "Edit", edit_course_path(course), class: "btn btn-sm bg-yellow-100 hover:bg-yellow-200 text-yellow-800 dark:bg-yellow-700 dark:hover:bg-yellow-600 dark:text-white" %>
      <%= button_to "Destroy", course, method: :delete, data: { turbo_confirm: "Are you sure?" }, class: "btn btn-sm bg-red-600 hover:bg-red-500 text-white dark:bg-red-700 dark:hover:bg-red-600" %>
    </div>
    
  </div>
</div>




```
adding + 
```
<%= link_to new_course_path do %>
  <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 -960 960 960" width="24px" fill="#FFD700">
    <path d="M440-280h80v-160h160v-80H520v-160h-80v160H280v80h160v160Zm40 200q-83 0-156-31.5T197-197q-54-54-85.5-127T80-480q0-83 31.5-156T197-763q54-54 127-85.5T480-880q83 0 156 31.5T763-763q54 54 85.5 127T880-480q0 83-31.5 156T763-197q-54 54-127 85.5T480-80Zm0-80q134 0 227-93t93-227q0-134-93-227t-227-93q-134 0-227 93t-93 227q0 134 93 227t227 93Zm0-320Z"/>
  </svg>
<% end %>

```
```

class HomeController < ApplicationController
  skip_before_action :authenticate_user!, only: [:index]

  def index
    @courses = Course.all.limit(3)
    @latest_courses = Course.order(created_at: :desc).limit(3)
  end
end

```


```
<% content_for :title, "Courses" %>




<div class="flex flex-col w-full">
  <div class="flex justify-between items-center mb-4">
    <h1 class="font-bold text-4xl text-center">Courses: <%= @courses.count %></h1>
    <div class="flex space-x-3">
      <%= link_to "Back", root_path, class: "rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white block font-medium" %>
      <%= link_to "New Course", new_course_path, class: "rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white block font-medium" %>
    </div>
  </div>

  <div class="w-full">
    <% if @courses.any? %>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <% @courses.each do |course| %>
          <div class="card bg-base-100 shadow-sm border border-base-content/5 dark:border-white/10 dark:bg-neutral text-neutral-content">
            <div class="card-body">
            
            <h2 class="card-title text-neutral dark:text-white">
  <%= link_to course.title, course_path(course), class: "hover:underline" %>
</h2>

              <p class="text-xs text-gray-400 mt-2">Created by: <%= course.user %></p>
              <p class="text-xs text-gray-400">Created at: <%= course.created_at.strftime("%b %d, %Y") if course.respond_to?(:created_at) %></p>

              <div class="card-actions justify-end mt-4">
                <%= link_to "Show", course, class: "btn btn-sm bg-gray-100 hover:bg-gray-200 text-black dark:bg-gray-700 dark:hover:bg-gray-600 dark:text-white" %>
                <%= link_to "Edit", edit_course_path(course), class: "btn btn-sm bg-yellow-100 hover:bg-yellow-200 text-yellow-800 dark:bg-yellow-700 dark:hover:bg-yellow-600 dark:text-white" %>
                <%= button_to "Destroy", course, method: :delete, data: { turbo_confirm: "Are you sure?" }, class: "btn btn-sm bg-red-600 hover:bg-red-500 text-white dark:bg-red-700 dark:hover:bg-red-600" %>
              </div>
            </div>
          </div>
        <% end %>
      </div>
    <% else %>
      <p class="text-center my-10 text-gray-600 dark:text-gray-300">No courses found.</p>
    <% end %>
  </div>
</div>




```



# 33. gem friendly_id - show user friendly links
```

bundle add friendly_id

```
```
rails generate friendly_id

```

```
rails g migration AddSlugToUsers slug:uniq
```

```


rails db:migrate

```


```
class Course < ApplicationRecord
  belongs_to :user
  has_rich_text :description

  extend FriendlyId
  # Usamos un solo `friendly_id`, con método personalizado
  friendly_id :generated_slug, use: :slugged

  validates :title, presence: true
  validates :description, presence: true, length: { minimum: 5 }

  def to_s
    title
  end

  def generated_slug
    require 'securerandom'
    @random_slug ||= SecureRandom.hex(4)
  end

  # Necesario para regenerar slug solo si está en blanco
  def should_generate_new_friendly_id?
    slug.blank?
  end
end

```

`app\controllers\courses_controller.rb`


```

  # Use callbacks to share common setup or constraints between actions.
    def set_course
      @course = Course.friendly.find(params[:id])
    end

```
Si hay error 
```
rails generate migration add_slug_to_courses slug:string:uniq


```
verificar que genere 
```
class AddSlugToCourses < ActiveRecord::Migration[6.1] # o tu versión de Rails
  def change
    add_column :courses, :slug, :string
    add_index :courses, :slug, unique: true
  end
end
```

```
rails db:migrate
```
```
rails c 
```




```
Course.find_each(&:save)
```



# 35. devise trackable (track user IP address, create users index page)

`app\controllers\users_controller.html.erb`
```
class HomeController < ApplicationController
  skip_before_action :authenticate_user!, :only => [:index]
  def index
    @courses = Course.all.limit(1)
    @latest_courses = Course.all.limit(3).order(created_at: :desc)

    
  end
end

```


`app\views\users\index.html.erb`

```
<div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
  <% @users.each do |user| %>
    <%= render 'users/user', user: user %>
  <% end %>
</div>

```



`app\views\users\_user.html.erb`


```

<div class="border rounded-lg shadow-md p-4 bg-white">
  <div class="flex items-center space-x-2 mb-4 text-gray-700 font-semibold text-lg">
    <i class="fa fa-user text-blue-500"></i>
    <span><%= user.email %></span>
  </div>

  <div class="text-sm text-gray-600 mb-2">
    <span>Signed up <%= time_ago_in_words(user.created_at) %> ago</span>
  </div>

  <div class="text-sm text-gray-600 mb-2">
    <span class="font-medium"><%= 'sign_in_count'.humanize %>:</span>
    <span><%= user.sign_in_count %></span>
  </div>

  <div class="space-y-1 text-sm text-gray-600">
    <div class="flex space-x-2">
      <span class="font-medium"><%= 'current_sign_in_at'.humanize %>:</span>
      <span><%= user.current_sign_in_at %></span>
    </div>
    <div class="flex space-x-2">
      <span class="font-medium"><%= 'last_sign_in_at'.humanize %>:</span>
      <span><%= user.last_sign_in_at %></span>
    </div>
    <div class="flex space-x-2">
      <span class="font-medium"><%= 'current_sign_in_ip'.humanize %>:</span>
      <span><%= user.current_sign_in_ip %></span>
    </div>
    <div class="flex space-x-2">
      <span class="font-medium"><%= 'last_sign_in_ip'.humanize %>:</span>
      <span><%= user.last_sign_in_ip %></span>
    </div>
  </div>
</div>
```




`app\models\user.rb`





```

  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable
  devise :database_authenticatable, :registerable,
  :recoverable, :rememberable, :validatable, :trackable


```
```
 rails g migration add_trackable_to_devise

```


```
class AddTrackableToDevise < ActiveRecord::Migration[8.0]
 def change
  add_column :users, :sign_in_count, :integer, default: 0, null: false
  add_column :users, :current_sign_in_at, :datetime
  add_column :users, :last_sign_in_at, :datetime
  add_column :users, :current_sign_in_ip, :inet
  add_column :users, :last_sign_in_ip, :inet
end
end

```



```
 rails db:migrate
```
`app\views\layouts\_navbar.html.erb`

```

   <%= link_to users_path, class: 'nav-link flex items-center space-x-2 text-gray-700 hover:text-blue-500' do %>
      <i class="fa fa-users"></i>
      <span>Users</span>
    <% end %>

```


# 37. devise confirmable in development pt1


`app\models\user.rb`

agregar confirmable al modelo user
```
  :recoverable, :rememberable, :validatable, :trackable, :confirmable
```
Agregar migracion para devise
```
rails g migration add confirmable_to_devise
```



```


class Add < ActiveRecord::Migration[8.0]
  def change
    add_column :users, :confirmation_token, :string
    add_column :users, :confirmed_at, :datetime
    add_column :users, :confirmation_sent_at, :datetime
    add_column :users, :unconfirmed_email, :string
    add_index :users, :confirmation_token, unique: true
    User.update_all confirmed_at: DateTime.now
  end
end


```
```
 rails db:migrate

```

Crear una cuenta nueva 

A message with a confirmation link has been sent to your email address. Please follow the link to activate your account.
```
http://localhost:3000/users/confirmation?confirmation_token=En57fi1WybmbFdZ5Q1gM

```

logearse

# 38. devise confirmable in development pt2

Enviar confirmacion de correo 

```
http://localhost:3000/users/confirmation?confirmation_token=G-2DMSzhM8LKyMzFKDzS

```
# 39. sendgrid - send emails in production


# 41. Amazon SES - better way to send emails in production

# 42. add more fields to courses



```
rails g migration add_fields_to_courses short_description:text language:string level:string price:integer
```
```
class AddFieldsToCourses < ActiveRecord::Migration[8.0]
  def change
    add_column :courses, :short_description, :text
    add_column :courses, :language, :string, default: "Spanish", null: false
    add_column :courses, :level, :string, default: "Beginner", null: false
    add_column :courses, :price, :integer, default: "0", null: false
  end
end
```

```
rails db:migrate

```

agregar los campos al controlador 
```

def course_params
      params.expect(course: [ :title, :description, :short_description, :price, :languaje, :level  ])
    end

```
```

bundle add simple_form

```

```
rails generate simple_form:install


```



`app\views\courses\_form.html.erb`

```
<%= simple_form_for(course, html: { class: "space-y-6 bg-white p-8 rounded-2xl shadow-md max-w-3xl mx-auto" }) do |f| %>
  <% if course.errors.any? %>
    <div class="bg-red-50 text-red-700 px-4 py-3 rounded-lg border border-red-300">
      <h2 class="font-semibold mb-2"><%= pluralize(course.errors.count, "error") %> impidieron guardar el curso:</h2>
      <ul class="list-disc list-inside text-sm">
        <% course.errors.full_messages.each do |message| %>
          <li><%= message %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <%= f.input :title, label_html: { class: "font-semibold" }, input_html: { class: "w-full border rounded-md px-4 py-2 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500" } %>

  <%= f.input :short_description, as: :text, label_html: { class: "font-semibold" },
      input_html: { rows: 2, class: "w-full border rounded-md px-4 py-2 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500" } %>

  <div>
    <%= f.label :description, class: "block font-semibold mb-1" %>
    <%= f.rich_text_area :description, class: "w-full border rounded-md px-4 py-2 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500" %>
    <small class="text-red-500"><%= f.error :description %></small>
  </div>

  <%= f.input :price, as: :integer, label_html: { class: "font-semibold" },
      input_html: { class: "w-full border rounded-md px-4 py-2 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500" } %>

  <%= f.input :language, label_html: { class: "font-semibold" }, collection: ["English", "Polish", "Russian"],
      prompt: "Select language",
      input_html: { class: "w-full border rounded-md px-4 py-2 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500" } %>

  <%= f.input :level, label_html: { class: "font-semibold" }, collection: ["Beginner", "Intermediate", "Advanced"],
      prompt: "Select level",
      input_html: { class: "w-full border rounded-md px-4 py-2 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500" } %>

  <div>
    <%= f.button :submit, "Guardar curso",
        class: "w-full sm:w-auto rounded-md bg-blue-600 hover:bg-blue-500 text-white font-medium px-6 py-3 transition" %>
  </div>
<% end %>


```

`app\views\courses\_course.html.erb`

```
<div id="<%= dom_id course %>" class="card bg-base-100 shadow-sm border border-base-content/5 dark:border-white/10 dark:bg-neutral text-neutral-content w-full sm:w-auto my-5">
  <div class="card-body space-y-2">

    <!-- Título como enlace -->
    <h2 class="card-title text-neutral dark:text-white">
      <%= link_to course.title, course_path(course), class: "hover:underline" %>
    </h2>

    <!-- Short Description -->
    <p class="text-sm text-gray-500 dark:text-gray-400 italic"><%= course.short_description %></p>

    <!-- Descripción (rich text safe) -->
    <div class="prose prose-sm dark:prose-invert max-w-none">
      <%= course.description.to_s %>
    </div>

    <!-- Precio -->
    <p class="text-sm text-neutral-content dark:text-gray-200">
      💸 <strong>Price:</strong> <%= number_to_currency(course.price, unit: "$") %>
    </p>

    <!-- Idioma -->
    <p class="text-sm text-neutral-content dark:text-gray-200">
      🌍 <strong>Language:</strong> <%= course.language %>
    </p>

    <!-- Nivel -->
    <p class="text-sm text-neutral-content dark:text-gray-200">
      📘 <strong>Level:</strong> <%= course.level %>
    </p>

    <!-- Metadata -->
    <p class="text-xs text-gray-400">
      👤 Created by: <%= course.user %>
    </p>
    <p class="text-xs text-gray-400">
      🕒 Created at: <%= course.created_at.strftime("%b %d, %Y") if course.respond_to?(:created_at) %>
    </p>

    <!-- Acciones -->
    <div class="card-actions justify-end mt-4">
      <%= link_to "Edit", edit_course_path(course), class: "btn btn-sm bg-yellow-100 hover:bg-yellow-200 text-yellow-800 dark:bg-yellow-700 dark:hover:bg-yellow-600 dark:text-white" %>
      <%= button_to "Destroy", course, method: :delete, data: { turbo_confirm: "Are you sure?" }, class: "btn btn-sm bg-red-600 hover:bg-red-500 text-white dark:bg-red-700 dark:hover:bg-red-600" %>
    </div>

  </div>
</div>

```
`db\seeds.rb`


```
# Carga de librería
require 'faker'

# Crea cursos usando el usuario
30.times do
  Course.create!(
    title: Faker::Educator.course_name,
    description: Faker::TvShows::GameOfThrones.quote,
    user_id: user.id,
    short_description: Faker::Quote.famous_last_words,
    language: Faker::ProgrammingLanguage.name,
    level: 'Beginner',
    price: Faker::Number.between(from: 1000, to: 20000)
  )
end

```

`app\views\courses\index.html.erb`

```

<% content_for :title, "Courses" %>

<div class="flex flex-col w-full">
  <div class="flex justify-between items-center mb-4">
    <h1 class="font-bold text-4xl text-center">Courses: <%= @courses.count %></h1>

    <div class="flex space-x-3">
      <%= link_to "Back", root_path, class: "rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white block font-medium" %>
      <%= link_to "New course", new_course_path, class: "rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white block font-medium" %>
    </div>
  </div>

  <% if @courses.any? %>
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
      <% @courses.each do |course| %>
        <div id="<%= dom_id course %>" class="card bg-base-100 shadow-sm border border-base-content/5 dark:border-white/10 dark:bg-neutral text-neutral-content w-full my-5">
          <div class="card-body space-y-2">
            <!-- Título como enlace -->
            <h2 class="card-title text-neutral dark:text-white">
              <%= link_to course.title, course_path(course), class: "hover:underline" %>
            </h2>

            <!-- Short Description -->
            <p class="text-sm text-gray-500 dark:text-gray-400 italic"><%= course.short_description %></p>

            <!-- Precio -->
            <p class="text-sm text-neutral-content dark:text-gray-200">
              💸 <strong>Price:</strong> <%= number_to_currency(course.price, unit: "$") %>
            </p>

            <!-- Idioma -->
            <p class="text-sm text-neutral-content dark:text-gray-200">
              🌍 <strong>Language:</strong> <%= course.language %>
            </p>

            <!-- Nivel -->
            <p class="text-sm text-neutral-content dark:text-gray-200">
              📘 <strong>Level:</strong> <%= course.level %>
            </p>

            <!-- Metadata -->
            <p class="text-xs text-gray-400">
              👤 Created by: <%= course.user %>
            </p>
            <p class="text-xs text-gray-400">
              🕒 Created at: <%= course.created_at.strftime("%b %d, %Y") if course.respond_to?(:created_at) %>
            </p>

            <!-- Acciones -->
            <div class="card-actions justify-end mt-4">
              <%= link_to "Show", course_path(course), class: "btn btn-sm bg-gray-100 hover:bg-gray-50 text-gray-800" %>
              <%= link_to "Edit", edit_course_path(course), class: "btn btn-sm bg-yellow-100 hover:bg-yellow-200 text-yellow-800 dark:bg-yellow-700 dark:hover:bg-yellow-600 dark:text-white" %>
              <%= button_to "Destroy", course, method: :delete, data: { turbo_confirm: "Are you sure?" }, class: "btn btn-sm bg-red-600 hover:bg-red-500 text-white dark:bg-red-700 dark:hover:bg-red-600" %>
            </div>
          </div>
        </div>
      <% end %>
    </div>
  <% else %>
    <p class="text-center my-10">No courses found.</p>
  <% end %>
</div>

```

# 43. gem ransack - level 1 - filter and search data in a table

```
bundle add ransack

```

# 45. gem ransack level 3 - search in navbar


```
```



# 47. gem public_activity - track all actions in the app

```
bundle add public_activity
```
`app\models\course.rb`

```
# PublicActivity
  include PublicActivity::Model


```
Migracion
```
 rails g public_activity:migration
```
```
rails db:migrate

```
`joinjob\config\routes.rb`
```
 get "activity", to: "home#activity", as: :home_activity
```

`home\activity.html.erb`

```
<h1 class="pt-16">Activity</h1>


<h3 class="text-center">
  Activity
  <span class="badge badge-info">
    <!-- Aquí va el conteo de actividades -->
    <!-- Por ejemplo, si usas ERB: -->
    <%= @activities.count %>
  </span>
</h3>

<p></p>

<ul class="list-group">
  <% @activities.each do |activity| %>
    <li class="list-group-item">
      <span><%= activity.id %></span>
      <span><%= activity.trackable_type %></span>
      <span><%= activity.trackable_id %></span>
      <span><%= link_to activity.trackable, activity.trackable %></span>
      <span><%= activity.key %></span>
      <span><%= activity.parameters %></span>
      <span><%= activity.owner %></span>
    </li>
  <% end %>
</ul>

```

`app\controllers\application_controller.rb`


```
class ApplicationController < ActionController::Base
  before_action :authenticate_user!
  include PublicActivity::StoreController #save current_user using gem public_activity
  # Only allow modern browsers supporting webp images, web push, badges, import maps, CSS nesting, and CSS :has.
  allow_browser versions: :modern
end


```
# 50. gem rolify - add roles to users
```
bundle add rolify

```

```
rails g rolify Role User
```
```
rails db:migrate
```  
```  

user = User.find(1)  

```  

```  
 user.add_role :admin
```  
```  
 user.add_role :admin
```  

`joinjob\app\models\user.rb`
Add defaul roll studient

```
class User < ApplicationRecord
  # Incluir los módulos de Devise
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :validatable,
         :trackable, :confirmable

  # Rolify para gestión de roles
  rolify

  # Asociación con cursos (ajusta si es necesario)
  has_many :courses

  # Mostrar el email al representar el usuario como string
  def to_s
    email
  end

  # Asignar roles automáticamente después de crear el usuario
  after_create :assign_default_role

  private

  def assign_default_role
    if User.count == 1
      # Primer usuario => admin, teacher y student
      self.add_role(:admin)
      self.add_role(:teacher)
      self.add_role(:student)
    else
      # Usuarios posteriores => teacher y student por defecto
      self.add_role(:teacher) unless self.has_role?(:teacher)
      self.add_role(:student) unless self.has_role?(:student)
    end
  end
end


```


# 51. gem rolify - edit user roles

```
class UsersController < ApplicationController

  before_action :set_user, only: [:edit, :update]



  def index
    @users = User.all.order(created_at: :desc)
  end

  def edit
  end
  
  def update
    if @user.update(user_params)
      redirect_to users_path, notice: 'User roles were successfully updated.'
    else
      render :edit
    end
  end
  
  private

  def set_user
    @user = User.find(params[:id])
  end

  def user_params
    params.require(:user).permit({role_ids: []})
  end

end
```


# 52. gem rolify - using role based access

`app\views\shared\_navigation.html.erb`


```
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

```

`app\controllers\courses_controller.rb`

```
  # GET /courses or /courses.json
  def index

    if current_user.has_role?(:admin)
    @ransack_courses = Course.ransack(params[:courses_search], search_key: :courses_search)
    @courses = @ransack_courses.result.includes(:user)
    else 
      redirect_to root_path, alert: "You are not authorized to view this page."
    end
  end


```
`app\models\role.rb`

```

  validates :name, presence: true
  validates_uniqueness_of :name


```
# 53. gem pundit - installation and example usecase

``


```
bundle add pundit
```

`joinjob-rails-app\app\controllers\application_controller.rb`
```
  include Pundit
  protect_from_forgery
  rescue_from Pundit::NotAuthorizedError, with: :user_not_authorized
```


```
rails g pundit:install


```
crea un neo pundit police
`joinjob-rails-app\app\controllers\application_controller.rb`
```

class ApplicationController < ActionController::Base
  before_action :authenticate_user!



  include Pundit
  protect_from_forgery
  rescue_from Pundit::NotAuthorizedError, with: :user_not_authorized



  include PublicActivity::StoreController #save current_user using gem public_activity
  # Only allow modern browsers supporting webp images, web push, badges, import maps, CSS nesting, and CSS :has.
  allow_browser versions: :modern



  before_action :set_global_variables, if: :user_signed_in?
  def set_global_variables
    @ransack_courses = Course.ransack(params[:courses_search], search_key: :courses_search) #navbar search
  end


  private

  def user_not_authorized #pundit
    flash[:alert] = "You are not authorized to perform this action."
    redirect_to(request.referrer || root_path)
  end

  
end
```

# 54. gem pundit - authorization for courses

Permitir para las demás acciones
```
class CoursePolicy < ApplicationPolicy
  class Scope < Scope
    def resolve
      scope.all
    end
  end
  
  def edit?
    @user.has_role?:admin || @record.user = @user
  end

  def update?
    @user.has_role?:admin || @record.user = @user
  end

  def new?
    @user.has_role?:teacher
  end

  def create?
    @user.has_role?:teacher
  end

  def destroy?
    @user.has_role?:admin || @record.user = @user
  end
end

```
```



class CoursesController < ApplicationController
  before_action :set_course, only: %i[show edit update destroy]

  # GET /courses or /courses.json
  def index

    if current_user.has_role?(:admin)
    @ransack_courses = Course.ransack(params[:courses_search], search_key: :courses_search)
    @courses = @ransack_courses.result.includes(:user)
    else 
      redirect_to root_path, alert: "You are not authorized to view this page."
    end
  end

  # GET /courses/1 or /courses/1.json
  def show
  end

  # GET /courses/new
  def new
    @course = Course.new
    authorize @course
  end

  # GET /courses/1/edit
  def edit
    authorize @course
  end

  # POST /courses or /courses.json
  def create
    @course = Course.new(course_params)
    authorize @course
    @course.user = current_user

    respond_to do |format|
      if @course.save
        format.html { redirect_to @course, notice: "Course was successfully created." }
        format.json { render :show, status: :created, location: @course }
      else
        format.html { render :new, status: :unprocessable_entity }
        format.json { render json: @course.errors, status: :unprocessable_entity }
      end
    end
  end

  # PATCH/PUT /courses/1 or /courses/1.json
  def update
    authorize @course
    respond_to do |format|
      if @course.update(course_params)
        format.html { redirect_to @course, notice: "Course was successfully updated." }
        format.json { render :show, status: :ok, location: @course }
      else
        format.html { render :edit, status: :unprocessable_entity }
        format.json { render json: @course.errors, status: :unprocessable_entity }
      end
    end
  end

  # DELETE /courses/1 or /courses/1.json
  def destroy
    authorize @course
    @course.destroy!
    respond_to do |format|
      format.html { redirect_to courses_path, status: :see_other, notice: "Course was successfully destroyed." }
      format.json { head :no_content }
    end
  end

  private

    def set_course
      @course = Course.friendly.find(params[:id])
    end

    def course_params
      params.require(:course).permit(
        :title, :description, :location, :short_description,
        :price, :language, :level, images: []
      )
    end
end

```
# 55. gem pundit - only admin can edit other users


`app/policies/course_policy.rb`

```
class CoursePolicy < ApplicationPolicy
  class Scope < Scope
    def resolve
      scope.all
    end
  end
  
  def edit?
    @user.has_role?(:admin) || @record.user_id == @user.id
  end

  def update?
    @user.has_role?(:admin) || @record.user_id == @user.id
  end

  def new?
    @user.has_role?(:teacher)
  end

  def create?
    @user.has_role?(:teacher)
  end

  def destroy?
    @user.has_role?(:admin) || @record.user_id == @user.id
  end
end

```
`app/policies/user_policy.rb`


```

class UserPolicy < ApplicationPolicy
  class Scope < Scope
    def resolve
      scope.all
    end
  end

  def edit?
    user.has_role?(:admin)
  end

  def update?
    user.has_role?(:admin)
  end
end



```


`app/views/courses/_course.html.haml`


```

  <div class="w-full sm:w-auto flex flex-col sm:flex-row space-x-2 space-y-2">
    <%= link_to "Show", course_path(course), class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <% if policy(course).edit? %>
  <div class="card-footer">
    <%= link_to 'Edit', edit_course_path(course), class: 'btn btn-sm btn-warning' %>
    <% if policy(course).destroy? %>
      <%= link_to 'Destroy', course, method: :delete, data: { confirm: 'Are you sure?' }, class: 'btn btn-sm btn-danger' %>
    <% end %>
  </div>
<% end %>

```



`app/views/users/_user.html.haml`


```





   <% if policy(user).edit? %>
  <%= link_to 'Edit roles', edit_user_path(user) %>
<% end %>




```




`app\models\user.rb`
Only addmin can edit roll

```



  validate :must_have_a_role, on: :update

  private
  def must_have_a_role
    unless roles.any?
      errors.add(:roles, "must have at least one role")
    end
  end


```

# 55. gem pundit - only admin can edit other users

crear pundit policy 
```
rails g pundit:policy user 
```


`app/controllers/users_controller.rb`


```
class UsersController < ApplicationController

  before_action :set_user, only: [:edit, :update]
  def index
    @q = User.ransack(params[:q])
    @users = @q.result(distinct: true)
  end



  
  def edit
    authorize @user
    @user = User.find(params[:id])
  end
  
  
  def update
    authorize @user
    if @user.update(user_params)
      redirect_to users_path, notice: 'User roles were successfully updated.'
    else
      render :edit
    end
  end
  
  private

  def set_user
    @user = User.find(params[:id])
  end

  def user_params
    params.require(:user).permit({role_ids: []})
  end

end



`app/models/user.rb`


```



`app/policies/user_policy.rb`
```

class UserPolicy < ApplicationPolicy
  class Scope < Scope
    def resolve
      scope.all
    end
  end
  
  def edit?
    @user.has_role?:admin
  end

  def update?
    @user.has_role?:admin
  end
end



```











# 56. gem pundit - user can see links only to allowed actions

`app\views\courses\_course.html.erb`


```
  validate :must_have_a_role, on: :update

  private
  def must_have_a_role
    unless roles.any?
      errors.add(:roles, "must have at least one role")
    end
  end

```








```

# Only addmin can edit roll

  validate :must_have_a_role, on: :update

  private
  def must_have_a_role
    unless roles.any?
      errors.add(:roles, "must have at least one role")
    end
  end


```



```




  <div class="w-full sm:w-auto flex flex-col sm:flex-row space-x-2 space-y-2">
    <%= link_to "Show", course_path(course), class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <% if policy(course).edit? %>
  <div class="card-footer">
    <%= link_to 'Edit', edit_course_path(course), class: 'btn btn-sm btn-warning' %>
    <% if policy(course).destroy? %>
      <%= link_to 'Destroy', course, method: :delete, data: { confirm: 'Are you sure?' }, class: 'btn btn-sm btn-danger' %>
    <% end %>
  </div>
<% end %>

```


# 57. gem friendly_id for users, user show

`app/controllers/users_controller.rb`

creo el metodo en el controlador 

```

def show 

end

  


```

```

  before_action :set_user, only: [:show, :edit, :update]

```
Agregamos frendly id en los parametros 
```
  def set_user
    @user = User.friendly.find(params[:id])
  end
```

creamos un archivo show.html.erb
`joinjob-rails-app\app\views\users\show.html.erb`
```
<%= render 'users/user', user: @user %>
```
`app/views/users/_user.html.haml`



```
<%= render 'users/user', user: @user %>
```

## error 

NoMethodError in UsersController#show
undefined method 'friendly' for class User
Did you mean?
friendly_id?




`app/models/user.rb`

```
 extend FriendlyId
  friendly_id :email, use: :slugged

```

migrar sluugs for users
```
rails g migration addSlugToUsers slug:uniq

```



```


class AddSlugColumnToUsers < ActiveRecord::Migration[6.0]
  def change
    unless column_exists?(:users, :slug)
      add_column :users, :slug, :string
    end

    unless index_exists?(:users, :slug)
      add_index :users, :slug, unique: true
    end
  end
end




```
```
rails c 
 User.find_each(&:save)

```

# 58. check if user is online

`app/controllers/application_controller.rb`

```
  after_action :user_activity


```

`app/controllers/application_controller.rb`

```
  
  def user_activity
    current_user.try :touch
  end

```

`app/models/user.rb`


```

 def online?
    updated_at > 2.minutes.ago
  end


```
`app/views/users/_user.html.haml`


```
 <%= user.online? %>
```



#59. add a Lessons table, friendly_id, styling



Scaffold 

```
rails g scaffold lessons title content:text course:references

```


```
rails db:migrate

```
`app\controllers\lessons_controller.rb`
```
 private
    # Use callbacks to share common setup or constraints between actions.
    def set_lesson
      @lesson = Lesson.friendly.find(params[:id])
    end
    
    def lesson_params
      params.require(:lesson).permit(:title, :content, :course_id)
    end

```

`joinjob-rails-app\app\models\course.rb`

```
   has_many :lessons, dependent: :destroy
    
```
    hacer validaciones en lessions 
```

class Lession < ApplicationRecord
  belongs_to :course
  validates :title, :content, :course, presence: true

  extend FriendlyId
  friendly_id :title, use: :slugged
end

    
```
crear slug para lessions


```
rails g migration addSlugToLessons slug:uniq
```
```
rails db:migrate
```

Modelos 
```


class Lesson < ApplicationRecord
  belongs_to :course

  validates :title, :content, :course, presence: true

  extend FriendlyId
  friendly_id :title, use: :slugged

end


```


```



class Course < ApplicationRecord
  geocoded_by :location
  reverse_geocoded_by :latitude, :longitude

    belongs_to :user
    has_many :lessons, dependent: :destroy
    
    has_many_attached :images
    has_rich_text :description

    validates :title, presence: true

    validates :description, :short_description, presence: true, length: { minimum: 5 }
    validates :language, :level, presence: true
    validates :price, presence: true, numericality: { greater_than_or_equal_to: 0 }
     def to_s
       title
     end


     def self.ransackable_attributes(auth_object = nil)
      %w[
        id
        title
        short_description
        description
        language
        level
        price
        user_id
        created_at
        updated_at
      ]
    end
   
    def self.ransackable_associations(auth_object = nil)
      %w[user]
    end


    LANGUAGES = [:"English", :"Russian", :"Polish", :"Spanish"]
    def self.languages
      LANGUAGES.map { |language| [language, language] }
    end
  
    LEVELS = [:"Beginner", :"Intermediate", :"Advanced"]
    def self.levels
      LEVELS.map { |level| [level, level] }
    end
  

# PublicActivity
include PublicActivity::Model
tracked owner: Proc.new{ |controller, model| controller.current_user }

     extend FriendlyId
     friendly_id :title, use: :slugged

validates_presence_of :location
after_validation :geocode_x_and_y


     private  

     def geocode_x_and_y
      return if location.blank?
    
      results = Geocoder.search(location)
      if results.present? && results.first&.coordinates.present?
        coords = results.first.coordinates
        self.latitude = coords[0]
        self.longitude = coords[1]
      end
    end
    

end




```



`app\app\views\lessons\_form.html.erb`

```

  <div class="my-5">
    <%= form.label :course_id %>
<%= form.collection_select :course_id, Course.all, :id, :title, { prompt: "Selecciona un curso" }, class: "..." %>

  </div>



```

`joinjob-rails-app\app\views\courses\_course.html.erb`


```

<div>
<strong class="block font-medium mb-1">Lessons:</strong>
<%= course.lessons.count %>
</div>



```


`joinjob-rails-app\app\controllers\courses_controller.rb`



```
# GET /courses/1 or /courses/1.json
  def show
    @lessons = @course.lessons
  end


```


`joinjob-rails-app\app\views\lessons\_card.html.erb`



```


<div id="<%= dom_id lesson %>" class="w-full sm:w-auto my-5 space-y-5">
  <div>

    <%= link_to lesson.title, lesson, class: "underline hover:text-gray-600 inline-block font-medium cursor-pointer" %>
  
  
    <%= lesson.title %>
  </div>
  <div>
    <strong class="block font-medium mb-1">Content:</strong>
    <%= lesson.content %>
  </div>
  <div>
    <strong class="block font-medium mb-1">Course:</strong>
    <%= lesson.course %>
  </div>


  <div class="w-full sm:w-auto flex flex-col sm:flex-row space-x-2 space-y-2">

  <%= link_to "Edit", edit_lesson_path(lesson), class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <%= button_to "Destroy", lesson, method: :delete, class: "w-full sm:w-auto rounded-md px-3.5 py-2.5 text-white bg-red-600 hover:bg-red-500 font-medium cursor-pointer", data: { turbo_confirm: "Are you sure?" } %>
</div>
</div>

```



`joinjob-rails-app\app\views\courses\show.html.erb`



```



   <h1 class="font-bold text-4xl">lessons</h1>
<% @lessons.each do |lesson| %>
  <%= render partial: "lessons/card", locals: { lesson: lesson } %>
<% end %>

```


# 60. public_activity for Lessons, create lessons inside courses
`joinjob-rails-app\app\views\lessons\_form.html.erb`


```
  <!-- Campo oculto para asociar la lección con un curso -->
  <%= form.hidden_field :course_id, value: lesson.course_id || params[:course_id] %>


```
`app/views/courses/show.html.haml`
```
    <%= link_to "New lesson", new_lesson_path(course_id: @course.id), class: "rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white block font-medium" %>
```

`joinjob-rails-app\app\models\lesson.rb`

```
  include PublicActivity::Model
  tracked owner: Proc.new{ |controller, model| controller.current_user }

  def to_s
    title
  end


```


61. action_text for Lessons, add breadcrumbs for lesson show
`app\models\lesson.rb`
```

has_rich_text :content 

```
`app\views\lessons\_form.html.erb`

```
<div class="my-5">
    <%= form.label :content %>
    <%= form.rich_text_area :content, rows: 4, class: ["block shadow-sm rounded-md border px-3 py-2 mt-2 w-full", {"border-gray-400 focus:outline-blue-600": lesson.errors[:content].none?, "border-red-400 focus:outline-red-600": lesson.errors[:content].any?}] %>
  </div>

```
```

<div class="breadcrumbs py-6 bg-base-300 pt-16">  
  <ul class="flex space-x-2 px-6 text-sm">
    <% if user_signed_in? %>
      <li><a><%= current_user.email %></a></li>
    <% end %>

    <li><%= link_to 'Courses', courses_path %></li>

    <% if defined?(@lesson) && @lesson.present? && @lesson.course.present? %>
      <li><%= link_to @lesson.course.title, course_path(@lesson.course) %></li>
      <li><%= link_to @lesson.title, lesson_path(@lesson) %></li>
    <% end %>
  </ul>
</div>
```


# 62. gem pundit - authorization for Lessons

`kevin\joinjob-rails-app\app\policies\lesson_policy.rb`
```
class LessonPolicy < ApplicationPolicy
class Scope < Scope
    def resolve
      scope.all
    end
  end
  
  def show?
    @user.has_role?(:admin) || @record.course.user_id == @user.id
  end
  
  def edit?
    @record.course.user_id == @user.id
  end

  def update?
    @record.course.user_id == @user.id
  end

  def new?
    #@user.has_role?(:teacher)
  end

  def create?
    #@user.has_role?(:teacher)
  end

  def destroy?
    @record.course.user_id == @user.id
  end
end
```
`app/controllers/lessons_controller.rb`



```

  # GET /lessons/1 or /lessons/1.json
  def show
    authorize @lesson
  end



  # GET /lessons/new
  def new
    @lesson = Lesson.new
  end


  # PATCH/PUT /lessons/1 or /lessons/1.json
  def update
    authorize @lesson





  # DELETE /lessons/1 or /lessons/1.json
  def destroy
    authorize @lesson
    @lesson.destroy!
```
restringir la vista de los botones 






# 63. nested resources. lessons in courses

```





<nav class="fixed top-30 w-full bg-[#FFD700] flex justify-between items-center h-16 px-10 shadow-md z-50">

  <!-- Navigation Links (left-aligned) -->
  <div class="flex items-center space-x-6">
    <% items = [
      ["JOINJOB", root_path],
      ["COURSES", courses_path],
      ["OPTIONS", edit_user_registration_path],
      ["USERS", users_path],
      ["MAP", explore_path],
      ["ACTIVITY", pages_activity_path],
      ["LESSONS", lessons_path]
    ].compact %>

    <% items.each do |label, path| %>
      <%= link_to label, path, class: "text-sm sm:text-base font-semibold text-black/80 hover:text-black transition-colors duration-200" %>
    <% end %>
  </div>

  <!-- Right Side: Auth Buttons -->
  <div class="flex  items-center space-x-4 border-l border-white/50 pl-6">
    <% if user_signed_in? %>
      <%= link_to 'Sign out',
          destroy_user_session_path,
          data: { turbo_method: :delete },
          class: "text-white bg-red-600 hover:bg-red-700 rounded-full font-medium text-sm px-4 py-2 transition duration-200 shadow-sm" %>
    <% else %>
      <%= link_to 'Sign in',
          new_user_session_path,
          class: "text-[#FFD700] bg-white hover:bg-gray-100 rounded-full font-medium text-sm px-4 py-2 transition duration-200 shadow-sm" %>
    <% end %>
  </div>
</nav>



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

# 64. gem pundit - authorization for Lessons create action


`app\policies\lesson_policy.rb`

```
   def create?
      #@user.has_role?(:teacher)
      @record.course.user_id == @user.id
    end
  

```
`app\policies\lesson_policy.rb`

en el metodo create
```
  authorize @lesson


```

en el metodo destroy
```
      format.html { redirect_to course_path(@course), status: :see_other, notice: "Lesson was successfully destroyed." }
```

delete:course_id
```

  def lesson_params
    params.require(:lesson).permit(:title, :content)
  end
end

```

# 67. gem exception_notification - catch errors in production
`config/environments/production.rb`
```

bundle add exception_notification
```


# 69. gem pagy for pagination

```
 bundle add pagy

```
crear 
`joinjob-rails-app\config\initializers\pagy.rb`

```
# encoding: utf-8Add commentMore actions
# frozen_string_literal: true

# Pagy initializer file (3.7.5)
# Customize only what you really need and notice that Pagy works also without any of the following lines.
# Should you just cherry pick part of this file, please maintain the require-order of the extras


# Extras
# See https://ddnexus.github.io/pagy/extras


# Backend Extras

# Array extra: Paginate arrays efficiently, avoiding expensive array-wrapping and without overriding
# See https://ddnexus.github.io/pagy/extras/array
# require 'pagy/extras/array'

# Countless extra: Paginate without any count, saving one query per rendering
# See https://ddnexus.github.io/pagy/extras/countless
# require 'pagy/extras/countless'
# Pagy::VARS[:cycle] = false    # default

# Elasticsearch Rails extra: Paginate `ElasticsearchRails::Results` objects
# See https://ddnexus.github.io/pagy/extras/elasticsearch_rails
# require 'pagy/extras/elasticsearch_rails'

# Searchkick extra: Paginate `Searchkick::Results` objects
# See https://ddnexus.github.io/pagy/extras/searchkick
# require 'pagy/extras/searchkick'


# Frontend Extras

# Bootstrap extra: Add nav, nav_js and combo_nav_js helpers and templates for Bootstrap pagination
# See https://ddnexus.github.io/pagy/extras/bootstrap
require 'pagy/extras/bootstrap'

# Bulma extra: Add nav, nav_js and combo_nav_js helpers and templates for Bulma pagination
# See https://ddnexus.github.io/pagy/extras/bulma
# require 'pagy/extras/bulma'

# Foundation extra: Add nav, nav_js and combo_nav_js helpers and templates for Foundation pagination
# See https://ddnexus.github.io/pagy/extras/foundation
# require 'pagy/extras/foundation'

# Materialize extra: Add nav, nav_js and combo_nav_js helpers for Materialize pagination
# See https://ddnexus.github.io/pagy/extras/materialize
# require 'pagy/extras/materialize'

# Navs extra: Add nav_js and combo_nav_js javascript helpers
# Notice: the other frontend extras add their own framework-styled versions,
# so require this extra only if you need the unstyled version
# See https://ddnexus.github.io/pagy/extras/navs
# require 'pagy/extras/navs'

# Semantic extra: Add nav, nav_js and combo_nav_js helpers for Semantic UI pagination
# See https://ddnexus.github.io/pagy/extras/semantic
# require 'pagy/extras/semantic'

# UIkit extra: Add nav helper and templates for UIkit pagination
# See https://ddnexus.github.io/pagy/extras/uikit
# require 'pagy/extras/uikit'

# Multi size var used by the *_nav_js helpers
# See https://ddnexus.github.io/pagy/extras/navs#steps
# Pagy::VARS[:steps] = { 0 => [2,3,3,2], 540 => [3,5,5,3], 720 => [5,7,7,5] }   # example


# Feature Extras

# Headers extra: http response headers (and other helpers) useful for API pagination
# See http://ddnexus.github.io/pagy/extras/headers
# require 'pagy/extras/headers'
# Pagy::VARS[:headers] = { page: 'Current-Page', items: 'Page-Items', count: 'Total-Count', pages: 'Total-Pages' }     # default

# Support extra: Extra support for features like: incremental, infinite, auto-scroll pagination
# See https://ddnexus.github.io/pagy/extras/support
# require 'pagy/extras/support'

# Items extra: Allow the client to request a custom number of items per page with an optional selector UI
# See https://ddnexus.github.io/pagy/extras/items
# require 'pagy/extras/items'
# Pagy::VARS[:items_param] = :items    # default
# Pagy::VARS[:max_items]   = 100       # default

# Overflow extra: Allow for easy handling of overflowing pages
# See https://ddnexus.github.io/pagy/extras/overflow
# require 'pagy/extras/overflow'
# Pagy::VARS[:overflow] = :empty_page    # default  (other options: :last_page and :exception)

# Metadata extra: Provides the pagination metadata to Javascript frameworks like Vue.js, react.js, etc.
# See https://ddnexus.github.io/pagy/extras/metadata
# you must require the shared internal extra (BEFORE the metadata extra) ONLY if you need also the :sequels
# require 'pagy/extras/shared'
# require 'pagy/extras/metadata'
# For performance reason, you should explicitly set ONLY the metadata you use in the frontend
# Pagy::VARS[:metadata] = [:scaffold_url, :count, :page, :prev, :next, :last]    # example

# Trim extra: Remove the page=1 param from links
# See https://ddnexus.github.io/pagy/extras/trim
# require 'pagy/extras/trim'



# Pagy Variables
# See https://ddnexus.github.io/pagy/api/pagy#variables
# All the Pagy::VARS are set for all the Pagy instances but can be overridden
# per instance by just passing them to Pagy.new or the #pagy controller method


# Instance variables
# See https://ddnexus.github.io/pagy/api/pagy#instance-variables
Pagy::VARS[:items] = 12                                   # default


# Other Variables
# See https://ddnexus.github.io/pagy/api/pagy#other-variables
# Pagy::VARS[:size]       = [1,4,4,1]                       # default
# Pagy::VARS[:page_param] = :page                           # default
# Pagy::VARS[:params]     = {}                              # default
# Pagy::VARS[:anchor]     = '#anchor'                       # example
# Pagy::VARS[:link_extra] = 'data-remote="true"'            # example


# Rails

# Rails: extras assets path required by the helpers that use javascript
# (pagy*_nav_js, pagy*_combo_nav_js, and pagy_items_selector_js)
# See https://ddnexus.github.io/pagy/extras#javascript
# Rails.application.config.assets.paths << Pagy.root.join('javascripts')


# I18n

# Pagy internal I18n: ~18x faster using ~10x less memory than the i18n gem
# See https://ddnexus.github.io/pagy/api/frontend#i18n
# Notice: No need to configure anything in this section if your app uses only "en"
# or if you use the i18n extra below
#
# Examples:
# load the "de" built-in locale:
# Pagy::I18n.load(locale: 'de')
#
# load the "de" locale defined in the custom file at :filepath:
# Pagy::I18n.load(locale: 'de', filepath: 'path/to/pagy-de.yml')
#
# load the "de", "en" and "es" built-in locales:
# (the first passed :locale will be used also as the default_locale)
# Pagy::I18n.load({locale: 'de'},
#                 {locale: 'en'},
#                 {locale: 'es'})
#
# load the "en" built-in locale, a custom "es" locale,
# and a totally custom locale complete with a custom :pluralize proc:
# (the first passed :locale will be used also as the default_locale)
# Pagy::I18n.load({locale: 'en'},
#                 {locale: 'es', filepath: 'path/to/pagy-es.yml'},
#                 {locale: 'xyz',  # not built-in
#                  filepath: 'path/to/pagy-xyz.yml',
#                  pluralize: lambda{|count| ... } )


# I18n extra: uses the standard i18n gem which is ~18x slower using ~10x more memory
# than the default pagy internal i18n (see above)
# See https://ddnexus.github.io/pagy/extras/i18n
# require 'pagy/extras/i18n'

# Default i18n key
# Pagy::VARS[:i18n_key] = 'pagy.item_name'   # default

```

`joinjob-rails-app\app\controllers\application_controller.rb`

```


  include Pagy::Backend  


```
add pagy in our pages controller 
```

  # GET /courses or /courses.json
  def index

    if current_user.has_role?(:admin)
    @ransack_courses = Course.ransack(params[:courses_search], search_key: :courses_search)
    @pagy, @courses = pagy(@ransack_courses.result.includes(:user))
    else 
      redirect_to root_path, alert: "You are not authorized to view this page."
    end
  end

```


`joinjob-rails-app\app\helpers\application_helper.rb`

```
module ApplicationHelper
    include Pagy::Frontend
end

```


`app\views\pages\index.html.erb`

```

      <!-- Index -->
      <div class="mb-12">
        <h1 class="text-3xl font-bold mb-4 text-gray-900">All Courses</h1>
        <div class="card-columns">
        <% @courses.each do |course| %>
          <%= render 'courses/course', course: course %>
        <% end %>
      </div>
      
      <%= pagy_bootstrap_nav(@pagy) %>
      </div>




```

```
`joinjob-rails-app\app\views\enrollments\_form.html.erb`


```

<%= form.label :course_id %>
<%= form.collection_select :course_id, Course.all, :id, :title, prompt: "Select a course", class: "block shadow-sm rounded-md border px-3 py-2 mt-2 w-full" %>


  <%= form.label :user_id %>
  <%= form.collection_select :user_id, User.all, :id, :email, prompt: "Select a user", class: "block shadow-sm rounded-md border px-3 py-2 mt-2 w-full" %>

```
`kevin\joinjob-rails-app\app\controllers\enrollments_controller.rb`

```
class EnrollmentsController < ApplicationController
  before_action :set_enrollment, only: [:show, :edit, :update, :destroy]Add commentMore actions

  def index
    @enrollments = Enrollment.all
  end

  def show
  end

  def new
    @enrollment = Enrollment.new
  end

  def edit
  end

  def create
    @enrollment = Enrollment.new(enrollment_params)
    @enrollment.price = @enrollment.course.price

    respond_to do |format|
      if @enrollment.save
        format.html { redirect_to @enrollment, notice: 'Enrollment was successfully created.' }
        format.json { render :show, status: :created, location: @enrollment }
      else
        format.html { render :new }
        format.json { render json: @enrollment.errors, status: :unprocessable_entity }
      end
    end
  end

  def update
    respond_to do |format|
      if @enrollment.update(enrollment_params)
        format.html { redirect_to @enrollment, notice: 'Enrollment was successfully updated.' }
        format.json { render :show, status: :ok, location: @enrollment }
      else
        format.html { render :edit }
        format.json { render json: @enrollment.errors, status: :unprocessable_entity }
      end
    end
  end

  def destroy
    @enrollment.destroy
    respond_to do |format|
      format.html { redirect_to enrollments_url, notice: 'Enrollment was successfully destroyed.' }
      format.json { head :no_content }
    end
  end

  private
    def set_enrollment
      @enrollment = Enrollment.find(params[:id])
    end

    def enrollment_params
      params.require(:enrollment).permit(:course_id, :user_id, :rating, :review)
    end
end
```








