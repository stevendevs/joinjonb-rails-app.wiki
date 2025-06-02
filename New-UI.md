```
<% content_for :title do %>
  JoinJob | Online Courses - Learn Anything, On Your Schedule
<% end %>


<div class="min-h-screen bg-gray-50 pt-16">



  <!-- Main 3-column layout -->
  <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 max-w-screen-xl mx-auto">
    
    <!-- Left Sidebar -->



<!-- Left Sidebar -->
<!-- Left Sidebar -->
<aside class="hidden lg:block lg:col-span-3 sticky top-24 self-start max-h-[calc(100vh-6rem)] overflow-y-auto">
  <div class="bg-white rounded-2xl shadow-lg border border-gray-200/50 backdrop-blur-sm p-6">
    
    <!-- Navigation -->
    <div class="mb-8">
      <h3 class="font-bold text-xl mb-6 text-gray-900 flex items-center">
        <svg class="w-5 h-5 mr-2 text-yellow-500" fill="currentColor" viewBox="0 0 24 24">
          <path d="M3 7v10a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2H5a2 2 0 00-2-2z"/>
          <path d="M8 1v6h8V1"/>
        </svg>
        Navigation
      </h3>
      
      <nav class="space-y-2">
        <li class="list-none">
          <%= link_to courses_path, class: "group flex items-center px-4 py-3 rounded-xl text-gray-700 font-medium hover:bg-yellow-50 hover:text-yellow-700 transition-all duration-300 hover:scale-105 hover:shadow-md" do %>
            <svg class="w-5 h-5 mr-3 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
            </svg>
            Courses
          <% end %>
        </li>
        
        <li class="list-none">
          <%= link_to users_path, class: "group flex items-center px-4 py-3 rounded-xl text-gray-700 font-medium hover:bg-yellow-50 hover:text-yellow-700 transition-all duration-300 hover:scale-105 hover:shadow-md" do %>
            <svg class="w-5 h-5 mr-3 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"/>
            </svg>
            Users
          <% end %>
        </li>

        <li class="list-none">
          <div class="<%= 'group flex items-center px-4 py-3 rounded-xl font-medium transition-all duration-300 hover:scale-105 hover:shadow-md ' + (current_page?(enrollments_path) ? 'bg-yellow-100 text-yellow-700 shadow-md' : 'text-gray-700 hover:bg-yellow-50 hover:text-yellow-700') %>">
            <%= link_to enrollments_path, class: 'flex items-center w-full' do %>
              <svg class="w-5 h-5 mr-3 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 11V7a4 4 0 118 0m-4 8v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2z"/>
              </svg>
              Enrollments
            <% end %>
          </div>
        </li>

        <li class="list-none">
          <%= link_to explore_path, class: "group flex items-center px-4 py-3 rounded-xl text-gray-700 font-medium hover:bg-yellow-50 hover:text-yellow-700 transition-all duration-300 hover:scale-105 hover:shadow-md" do %>
            <svg class="w-5 h-5 mr-3 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7"/>
            </svg>
            Map
          <% end %>
        </li>

        <li class="list-none">
          <%= link_to pages_activity_path, class: "group flex items-center px-4 py-3 rounded-xl text-gray-700 font-medium hover:bg-yellow-50 hover:text-yellow-700 transition-all duration-300 hover:scale-105 hover:shadow-md" do %>
            <svg class="w-5 h-5 mr-3 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
            </svg>
            Activity
          <% end %>
        </li>

        <li class="list-none">
          <%= link_to edit_user_registration_path, class: "group flex items-center px-4 py-3 rounded-xl text-gray-700 font-medium hover:bg-yellow-50 hover:text-yellow-700 transition-all duration-300 hover:scale-105 hover:shadow-md" do %>
            <svg class="w-5 h-5 mr-3 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
            </svg>
            Settings
          <% end %>
        </li>
      </nav>
    </div>

    <!-- Trending Topics -->
    <div>
      <h3 class="font-bold text-lg mb-4 text-gray-900 flex items-center">
        <svg class="w-5 h-5 mr-2 text-yellow-500" fill="currentColor" viewBox="0 0 24 24">
          <path d="M13 10V3L4 14h7v7l9-11h-7z"/>
        </svg>
        Trending Topics
      </h3>
      <div class="space-y-3">
        <div class="group bg-gradient-to-r from-blue-50 to-indigo-50 border border-blue-100 rounded-xl p-4 hover:shadow-lg transition-all duration-300 cursor-pointer hover:scale-105">
          <p class="text-xs text-blue-600 font-medium">Trending in Technology</p>
          <p class="font-bold text-gray-800 group-hover:text-blue-700 transition-colors">#WebDevelopment</p>
          <p class="text-xs text-gray-500 mt-1">5.2K courses</p>
        </div>
        
        <div class="group bg-gradient-to-r from-green-50 to-emerald-50 border border-green-100 rounded-xl p-4 hover:shadow-lg transition-all duration-300 cursor-pointer hover:scale-105">
          <p class="text-xs text-green-600 font-medium">Trending in Science</p>
          <p class="font-bold text-gray-800 group-hover:text-green-700 transition-colors">#DataScience</p>
          <p class="text-xs text-gray-500 mt-1">3.8K courses</p>
        </div>
        
        <div class="group bg-gradient-to-r from-purple-50 to-pink-50 border border-purple-100 rounded-xl p-4 hover:shadow-lg transition-all duration-300 cursor-pointer hover:scale-105">
          <p class="text-xs text-purple-600 font-medium">Trending in Design</p>
          <p class="font-bold text-gray-800 group-hover:text-purple-700 transition-colors">#UXDesign</p>
          <p class="text-xs text-gray-500 mt-1">2.4K courses</p>
        </div>
      </div>
    </div>
  </div>
</aside>
    
    <!-- Main Content (Middle Column) -->
    <!-- Main Content (Middle Column) -->
    <main class="lg:col-span-6 space-y-8">
      
      <!-- Hero Section -->
      <div class="bg-gradient-to-r from-yellow-400 via-yellow-500 to-amber-500 rounded-3xl shadow-2xl p-8 md:p-12 text-center border border-yellow-300/30 relative overflow-hidden">
        <!-- Background Pattern -->
        <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width="20" height="20" xmlns="http://www.w3.org/2000/svg"%3E%3Cg fill="%23ffffff" fill-opacity="0.1"%3E%3Ccircle cx="10" cy="10" r="1"/%3E%3C/g%3E%3C/svg%3E')] opacity-30"></div>
        
        <div class="relative z-10 max-w-3xl mx-auto space-y-6">
          <h1 class="text-4xl md:text-6xl font-black text-white drop-shadow-lg">
            Hello there! 👋
          </h1>
          <p class="text-lg md:text-xl text-white/90 font-medium leading-relaxed">
            Welcome to JoinJob - Your gateway to free, high-quality online courses. 
            Learn from industry experts and advance your career at your own pace.
          </p>
          
          <div class="flex flex-col sm:flex-row gap-4 justify-center mt-8">
            <%= link_to courses_path, class: "group bg-white text-yellow-600 font-bold px-8 py-4 rounded-full hover:bg-gray-50 transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105 flex items-center justify-center" do %>
              <svg class="w-5 h-5 mr-2 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
              </svg>
              Explore Courses
            <% end %>
            
            <%= link_to users_path, class: "group bg-white/20 backdrop-blur-sm text-white font-bold px-8 py-4 rounded-full hover:bg-white/30 transition-all duration-300 border border-white/30 hover:border-white/50 flex items-center justify-center" do %>
              <svg class="w-5 h-5 mr-2 group-hover:scale-110 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"/>
              </svg>
              Meet Instructors
            <% end %>
          </div>
        </div>
      </div>

      <!-- Newest Courses Section -->
      <div class="space-y-6">
        <div class="flex items-center justify-between">
          <h2 class="text-3xl font-bold text-gray-900 flex items-center">
            <svg class="w-8 h-8 mr-3 text-yellow-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
            </svg>
            Newest Courses
          </h2>
          <%= link_to courses_path, class: "text-yellow-600 hover:text-yellow-700 font-semibold flex items-center group transition-colors" do %>
            View All
            <svg class="w-4 h-4 ml-1 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
            </svg>
          <% end %>
        </div>

        <% if @latest_courses.any? %>
          <div class="space-y-4">
            <% @latest_courses.each do |course| %>
              <div class="group bg-white rounded-2xl shadow-lg border border-gray-200/50 overflow-hidden hover:shadow-xl transition-all duration-500 hover:scale-[1.02] backdrop-blur-sm">
                <div class="p-6 md:p-8">
                  <div class="flex flex-col md:flex-row md:items-center justify-between">
                    <div class="flex-1">
                      <div class="flex items-start space-x-4">
                        <div class="w-12 h-12 bg-gradient-to-br from-yellow-400 to-amber-500 rounded-xl flex items-center justify-center flex-shrink-0 shadow-lg">
                          <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
                          </svg>
                        </div>
                        
                        <div class="flex-1 min-w-0">
                          <h3 class="text-xl md:text-2xl font-bold text-gray-900 mb-2 group-hover:text-yellow-600 transition-colors">
                            <%= link_to course.title, course_path(course), class: "hover:underline" %>
                          </h3>
                          
                          <div class="flex flex-wrap items-center gap-4 text-sm text-gray-600 mb-4">
                            <div class="flex items-center">
                              <svg class="w-4 h-4 mr-1.5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                              </svg>
                              <span class="font-medium"><%= course.user %></span>
                            </div>
                            
                            <div class="flex items-center">
                              <svg class="w-4 h-4 mr-1.5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3a2 2 0 012-2h4a2 2 0 012 2v4M8 7h8M8 7l-2 2v6a2 2 0 002 2h8a2 2 0 002-2V9l-2-2"/>
                              </svg>
                              <span><%= course.created_at.strftime("%b %d, %Y") %></span>
                            </div>
                            
                            <div class="flex items-center">
                              <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-green-100 text-green-800">
                                <svg class="w-3 h-3 mr-1" fill="currentColor" viewBox="0 0 8 8">
                                  <circle cx="4" cy="4" r="3"/>
                                </svg>
                                New
                              </span>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>

                    <div class="flex flex-col sm:flex-row gap-3 mt-6 md:mt-0 md:ml-6">
                      <%= link_to "View Course", course_path(course), 
                        class: "group relative overflow-hidden bg-gradient-to-r from-yellow-400 to-amber-500 hover:from-yellow-500 hover:to-amber-600 text-white font-semibold px-6 py-3 rounded-xl transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105 flex items-center justify-center",
                        data: { turbo_frame_tag: :courses} %>

                      <% if policy(course).edit? %>
                        <div class="flex gap-2">
                          <%= link_to 'Edit', edit_course_path(course), 
                            class: 'bg-blue-500 hover:bg-blue-600 text-white font-medium px-4 py-3 rounded-xl transition-all duration-300 shadow-md hover:shadow-lg hover:scale-105 flex items-center justify-center' %>

                          <% if policy(course).destroy? %>
                            <%= link_to 'Delete', course_path(course), method: :delete, 
                              data: { confirm: 'Are you sure you want to delete this course?' }, 
                              class: 'bg-red-500 hover:bg-red-600 text-white font-medium px-4 py-3 rounded-xl transition-all duration-300 shadow-md hover:shadow-lg hover:scale-105 flex items-center justify-center' %>
                          <% end %>
                        </div>
                      <% end %>
                    </div>
                  </div>
                </div>
              </div>
            <% end %>
          </div>
        <% else %>
          <div class="text-center py-16 bg-white rounded-2xl shadow-lg border border-gray-200/50">
            <svg class="w-16 h-16 mx-auto text-gray-300 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
            </svg>
            <p class="text-xl text-gray-500 font-medium">No courses available yet</p>
            <p class="text-gray-400 mt-2">Be the first to create a course!</p>
          </div>
        <% end %>
      </div>

      <!-- Divider -->
      <div class="relative">
        <div class="absolute inset-0 flex items-center">
          <div class="w-full border-t border-gray-200"></div>
        </div>
        <div class="relative flex justify-center">
          <span class="px-6 py-2 bg-gradient-to-r from-gray-50 to-white text-gray-500 font-medium rounded-full border border-gray-200">
            Featured Content
          </span>
        </div>
      </div>

      <!-- Popular Section -->
      <div class="space-y-6">
        <div class="flex items-center justify-between">
          <h2 class="text-3xl font-bold text-gray-900 flex items-center">
            <svg class="w-8 h-8 mr-3 text-red-500" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
            </svg>
            Popular Courses
          </h2>
          <%= link_to courses_path, class: "text-red-600 hover:text-red-700 font-semibold flex items-center group transition-colors" do %>
            View All
            <svg class="w-4 h-4 ml-1 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
            </svg>
          <% end %>
        </div>

        <% if @courses.any? %>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <% @courses.each do |course| %>
              <div class="group bg-white rounded-2xl shadow-lg border border-gray-200/50 overflow-hidden hover:shadow-xl transition-all duration-500 hover:scale-[1.02] backdrop-blur-sm">
                <div class="p-6">
                  <div class="flex items-start space-x-4 mb-4">
                    <div class="w-10 h-10 bg-gradient-to-br from-red-400 to-pink-500 rounded-lg flex items-center justify-center flex-shrink-0 shadow-md">
                      <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                      </svg>
                    </div>
                    
                    <div class="flex-1 min-w-0">
                      <h3 class="text-lg font-bold text-gray-900 mb-2 group-hover:text-red-600 transition-colors line-clamp-2">
                        <%= link_to course.title, course_path(course), class: "hover:underline" %>
                      </h3>
                      
                      <div class="space-y-2 text-sm text-gray-600 mb-4">
                        <div class="flex items-center">
                          <svg class="w-4 h-4 mr-1.5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                          </svg>
                          <span class="font-medium"><%= course.user %></span>
                        </div>
                        
                        <div class="flex items-center">
                          <svg class="w-4 h-4 mr-1.5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3a2 2 0 012-2h4a2 2 0 012 2v4M8 7h8M8 7l-2 2v6a2 2 0 002 2h8a2 2 0 002-2V9l-2-2"/>
                          </svg>
                          <span><%= course.created_at.strftime("%b %d, %Y") if course.respond_to?(:created_at) %></span>
                        </div>
                      </div>
                    </div>
                  </div>

                  <div class="flex flex-wrap gap-2 justify-end">
                    <%= link_to "View", course, 
                      class: "px-4 py-2 text-sm font-medium rounded-lg bg-gray-100 text-gray-800 hover:bg-gray-200 transition-all duration-300 hover:scale-105" %>
                    <%= link_to "Edit", edit_course_path(course), 
                      class: "px-4 py-2 text-sm font-medium rounded-lg bg-blue-100 text-blue-800 hover:bg-blue-200 transition-all duration-300 hover:scale-105" %>
                    <%= button_to "Delete", course, method: :delete, 
                      data: { turbo_confirm: "Are you sure?" }, 
                      class: "px-4 py-2 text-sm font-medium rounded-lg bg-red-500 text-white hover:bg-red-600 transition-all duration-300 hover:scale-105" %>
                  </div>
                </div>
              </div>
            <% end %>
          </div>
        <% else %>
          <div class="text-center py-16 bg-white rounded-2xl shadow-lg border border-gray-200/50">
            <svg class="w-16 h-16 mx-auto text-gray-300 mb-4" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
            </svg>
            <p class="text-xl text-gray-500 font-medium">No popular courses yet</p>
            <p class="text-gray-400 mt-2">Check back later for trending content!</p>
          </div>
        <% end %>
      </div>

      <!-- Divider -->
      <div class="relative">
        <div class="absolute inset-0 flex items-center">
          <div class="w-full border-t border-gray-200"></div>
        </div>
        <div class="relative flex justify-center">
          <span class="px-6 py-2 bg-gradient-to-r from-gray-50 to-white text-gray-500 font-medium rounded-full border border-gray-200">
            Highly Rated
          </span>
        </div>
      </div>

      <!-- Top Rating Section -->
      <div class="space-y-6">
        <div class="flex items-center justify-between">
          <h2 class="text-3xl font-bold text-gray-900 flex items-center">
            <svg class="w-8 h-8 mr-3 text-yellow-500" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
            </svg>
            Top Rated Courses
          </h2>
          <%= link_to courses_path, class: "text-yellow-600 hover:text-yellow-700 font-semibold flex items-center group transition-colors" do %>
            View All
            <svg class="w-4 h-4 ml-1 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
            </svg>
          <% end %>
        </div>

        <% if @courses.any? %>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <% @courses.each do |course| %>
              <div class="group bg-white rounded-2xl shadow-lg border border-gray-200/50 overflow-hidden hover:shadow-xl transition-all duration-500 hover:scale-[1.02] backdrop-blur-sm">
                <div class="p-6">
                  <div class="flex items-start space-x-4 mb-4">
                    <div class="w-10 h-10 bg-gradient-to-br from-yellow-400 to-amber-500 rounded-lg flex items-center justify-center flex-shrink-0 shadow-md">
                      <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                      </svg>
                    </div>
                    
                    <div class="flex-1 min-w-0">
                      <h3 class="text-lg font-bold text-gray-900 mb-2 group-hover:text-yellow-600 transition-colors line-clamp-2">
                        <%= link_to course.title, course_path(course), class: "hover:underline" %>
                      </h3>
                      
                      <div class="space-y-2 text-sm text-gray-600 mb-4">
                        <div class="flex items-center justify-between">
                          <div class="flex items-center">
                            <svg class="w-4 h-4 mr-1.5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                            </svg>
                            <span class="font-medium"><%= course.user %></span>
                          </div>
                          
                          <div class="flex items-center">
                            <div class="flex text-yellow-400">
                              <% 5.times do %>
                                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                                  <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                                </svg>
                              <% end %>
                            </div>
                            <span class="ml-2 text-sm text-gray-600 font-medium">5.0</span>
                          </div>
                        </div>
                        
                        <div class="flex items-center">
                          <svg class="w-4 h-4 mr-1.5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3a2 2 0 012-2h4a2 2 0 012 2v4M8 7h8M8 7l-2 2v6a2 2 0 002 2h8a2 2 0 002-2V9l-2-2"/>
                          </svg>
                          <span><%= course.created_at.strftime("%b %d, %Y") if course.respond_to?(:created_at) %></span>
                        </div>
                      </div>
                    </div>
                  </div>

                  <div class="flex flex-wrap gap-2 justify-end">
                    <%= link_to "View", course, 
                      class: "px-4 py-2 text-sm font-medium rounded-lg bg-gray-100 text-gray-800 hover:bg-gray-200 transition-all duration-300 hover:scale-105" %>
                    <%= link_to "Edit", edit_course_path(course), 
                      class: "px-4 py-2 text-sm font-medium rounded-lg bg-blue-100 text-blue-800 hover:bg-blue-200 transition-all duration-300 hover:scale-105" %>
                    <%= button_to "Delete", course, method: :delete, 
                      data: { turbo_confirm: "Are you sure?" }, 
                      class: "px-4 py-2 text-sm font-medium rounded-lg bg-red-500 text-white hover:bg-red-600 transition-all duration-300 hover:scale-105" %>
                  </div>
                </div>
              </div>
            <% end %>
          </div>
        <% else %>
          <div class="text-center py-16 bg-white rounded-2xl shadow-lg border border-gray-200/50">
            <svg class="w-16 h-16 mx-auto text-gray-300 mb-4" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
            </svg>
            <p class="text-xl text-gray-500 font-medium">No rated courses yet</p>
            <p class="text-gray-400 mt-2">Be the first to rate a course!</p>
          </div>
        <% end %>
      </div>
    </main>
    
    <!-- Right Sidebar -->
    <aside class="hidden lg:block lg:col-span-3 sticky top-4 self-start h-screen border-l border-gray-200">
      <div class="p-4">
        <h3 class="font-bold text-lg mb-4 text-gray-800">Stats Overview</h3>
        
        <!-- Stats Cards (Vertical Layout) -->
        <div class="space-y-4">
          <!-- Card 1: Total Courses -->
          <div class="bg-white rounded-lg shadow-sm p-4 text-center hover:shadow-md transition-shadow border border-gray-100">
            <div class="text-3xl text-blue-500 mb-2">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8 mx-auto" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
              </svg>
            </div>
            <p class="text-2xl font-bold text-gray-800"><%= Course.count %></p>
            <p class="text-gray-600 font-medium">Online Courses</p>
            <div class="mt-2 text-xs text-gray-500">Explore a variety of fresh topics</div>
          </div>

          <!-- Card 2: Instructors -->
          <div class="bg-white rounded-lg shadow-sm p-4 text-center hover:shadow-md transition-shadow border border-gray-100">
            <div class="text-3xl text-blue-500 mb-2">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8 mx-auto" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
              </svg>
            </div>
            <p class="text-2xl font-bold text-gray-800"><%= Course.distinct.count(:user_id) %></p>
            <p class="text-gray-600 font-medium">Expert Instructors</p>
            <div class="mt-2 text-xs text-gray-500">Find the right instructor for you</div>
          </div>

          <!-- Card 3: Active Learners -->
          <div class="bg-white rounded-lg shadow-sm p-4 text-center hover:shadow-md transition-shadow border border-gray-100">
            <div class="text-3xl text-blue-500 mb-2">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8 mx-auto" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />
              </svg>
            </div>
            <p class="text-2xl font-bold text-gray-800"><%= User.count %></p>
            <p class="text-gray-600 font-medium">Active Learners</p>
            <div class="mt-2 text-xs text-gray-500">Join the knowledge sharing community</div>
          </div>
        </div>
        
        <!-- Trending Topics -->
        <div class="mt-8">
          <h3 class="font-bold text-lg mb-4 text-gray-800">Trending Topics</h3>
          <div class="space-y-3">
            <div class="p-2 hover:bg-gray-100 rounded-md cursor-pointer">
              <p class="text-xs text-gray-500">Trending in Technology</p>
              <p class="font-medium">#WebDevelopment</p>
              <p class="text-xs text-gray-500">5.2K courses</p>
            </div>
            <div class="p-2 hover:bg-gray-100 rounded-md cursor-pointer">
              <p class="text-xs text-gray-500">Trending in Science</p>
              <p class="font-medium">#DataScience</p>
              <p class="text-xs text-gray-500">3.8K courses</p>
            </div>
            <div class="p-2 hover:bg-gray-100 rounded-md cursor-pointer">
              <p class="text-xs text-gray-500">Trending in Design</p>
              <p class="font-medium">#UXDesign</p>
              <p class="text-xs text-gray-500">2.4K courses</p>
            </div>
          </div>
        </div>
      </div>
    </aside>
  </div>
</div>




























```



```


<nav class="fixed top-0 w-full bg-gradient-to-r from-amber-400 via-yellow-500 to-amber-500 shadow-xl border-b border-yellow-300/30 z-50 backdrop-blur-sm" data-controller="mobile-menu">   
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="flex items-center justify-between h-16">
      
      <!-- Logo Section -->
      <div class="flex items-center flex-shrink-0">
        <%= link_to root_path, class: "group flex items-center space-x-2 transition-all duration-300 hover:scale-105" do %>
          <div class="w-10 h-10 bg-white/20 backdrop-blur-sm rounded-xl flex items-center justify-center shadow-lg group-hover:shadow-xl transition-all duration-300">
            <svg class="w-6 h-6 text-white" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
            </svg>
          </div>
          <h1 class="text-2xl font-black text-white group-hover:text-white/90 transition-colors tracking-tight">
            JoinJob
          </h1>
        <% end %>
      </div>

      <!-- Search Bar (Admin Only) -->
      <% if current_user && current_user.has_role?(:admin) %>
        <div class="hidden md:flex flex-1 max-w-2xl mx-8">
          <%= search_form_for @ransack_courses, as: :courses_search, url: courses_path, class: "relative w-full group" do |f| %>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-white/60 group-focus-within:text-white transition-colors" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                </svg>
              </div>
              <%= f.search_field :title_cont, 
                placeholder: 'Search courses, instructors, topics...', 
                autocomplete: :off, 
                class: "w-full pl-12 pr-32 py-3 bg-white/10 backdrop-blur-sm border border-white/20 rounded-full text-white placeholder-white/70 focus:outline-none focus:ring-2 focus:ring-white/40 focus:border-white/40 focus:bg-white/15 transition-all duration-300 text-sm" %>
              <%= f.submit 'Search', 
                class: "absolute right-2 top-1/2 -translate-y-1/2 px-6 py-1.5 text-sm font-semibold text-yellow-600 bg-white rounded-full hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-white/40 transition-all duration-300 cursor-pointer shadow-sm hover:shadow-md" %>
            </div>
          <% end %>
        </div>
      <% end %>

      <!-- Desktop Menu -->
      <div class="hidden md:flex items-center space-x-4">
        <% if user_signed_in? %>
          <!-- User Avatar and Status -->
          <div class="flex items-center space-x-3">
            <div class="relative group">
              <div class="w-10 h-10 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center text-white font-bold text-sm border-2 border-white/30 group-hover:border-white/50 transition-all duration-300 shadow-lg">
                <%= current_user.email.first(2).upcase %>
              </div>
              <span class="<%= current_user&.online? ? 'bg-green-400 shadow-green-400/50' : 'bg-gray-400' %> absolute -bottom-0.5 -right-0.5 w-4 h-4 border-2 border-white rounded-full shadow-lg transition-all duration-300"></span>
              
              <!-- Tooltip -->
              <div class="absolute -bottom-12 left-1/2 -translate-x-1/2 px-3 py-1 bg-gray-900 text-white text-xs rounded-lg opacity-0 group-hover:opacity-100 transition-opacity duration-300 pointer-events-none whitespace-nowrap">
                <%= current_user&.online? ? 'Online' : 'Offline' %>
                <div class="absolute -top-1 left-1/2 -translate-x-1/2 w-2 h-2 bg-gray-900 rotate-45"></div>
              </div>
            </div>
            
            <div class="hidden lg:block">
              <p class="text-white/90 font-medium text-sm">Welcome back!</p>
              <p class="text-white/70 text-xs truncate max-w-32"><%= current_user.email %></p>
            </div>
          </div>

          <!-- Sign Out Button -->
          <%= link_to 'Sign out',
            destroy_user_session_path,
            data: { turbo_method: :delete },
            class: "group relative overflow-hidden bg-red-500 hover:bg-red-600 text-white font-semibold px-6 py-2.5 rounded-full transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105 border border-red-400/50" %>
        <% else %>
          <!-- Sign In Button -->
          <%= link_to 'Sign in',
            new_user_session_path,
            class: "group relative overflow-hidden bg-white hover:bg-gray-50 text-yellow-600 font-semibold px-8 py-2.5 rounded-full transition-all duration-300 shadow-lg hover:shadow-xl hover:scale-105 border border-white/20" %>
        <% end %>
      </div>

      <!-- Mobile Menu Button -->
      <div class="md:hidden">
        <button data-action="click->mobile-menu#toggleMenu" 
          class="p-2 rounded-xl bg-white/10 backdrop-blur-sm text-white hover:bg-white/20 focus:outline-none focus:ring-2 focus:ring-white/40 transition-all duration-300 shadow-lg">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div data-mobile-menu-target="menu" 
      class="md:hidden hidden border-t border-white/20 bg-gradient-to-r from-amber-400/95 via-yellow-500/95 to-amber-500/95 backdrop-blur-sm">
      <div class="px-4 py-6 space-y-4">
        
        <!-- Mobile Search (Admin Only) -->
        <% if current_user && current_user.has_role?(:admin) %>
          <%= search_form_for @ransack_courses, as: :courses_search, url: courses_path, class: "mb-6" do |f| %>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-white/60" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                </svg>
              </div>
              <%= f.search_field :title_cont, 
                placeholder: 'Search courses...', 
                autocomplete: :off, 
                class: "w-full pl-12 pr-4 py-3 bg-white/10 backdrop-blur-sm border border-white/20 rounded-full text-white placeholder-white/70 focus:outline-none focus:ring-2 focus:ring-white/40 text-sm" %>
            </div>
            <%= f.submit 'Search', 
              class: "w-full mt-3 py-3 text-sm font-semibold text-yellow-600 bg-white rounded-full hover:bg-gray-50 transition-colors cursor-pointer shadow-sm" %>
          <% end %>
        <% end %>

        <% if user_signed_in? %>
          <!-- Mobile User Info -->
          <div class="flex items-center space-x-3 p-4 bg-white/10 backdrop-blur-sm rounded-2xl border border-white/20">
            <div class="relative">
              <div class="w-12 h-12 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center text-white font-bold border-2 border-white/30">
                <%= current_user.email.first(2).upcase %>
              </div>
              <span class="<%= current_user&.online? ? 'bg-green-400' : 'bg-gray-400' %> absolute -bottom-0.5 -right-0.5 w-4 h-4 border-2 border-white rounded-full"></span>
            </div>
            <div>
              <p class="text-white font-medium">Welcome back!</p>
              <p class="text-white/70 text-sm truncate"><%= current_user.email %></p>
            </div>
          </div>

          <!-- Mobile Sign Out -->
          <%= link_to 'Sign out',
            destroy_user_session_path,
            data: { turbo_method: :delete },
            class: "block w-full text-center py-3 bg-red-500 hover:bg-red-600 text-white font-semibold rounded-full transition-colors shadow-lg" %>
        <% else %>
          <!-- Mobile Sign In -->
          <%= link_to 'Sign in',
            new_user_session_path,
            class: "block w-full text-center py-3 bg-white hover:bg-gray-50 text-yellow-600 font-semibold rounded-full transition-colors shadow-lg" %>
        <% end %>
      </div>
    </div>
  </div>
</nav>


```
```
<nav class="fixed top-0 w-full bg-joinjob-yellow z-50 " data-controller="mobile-menu">
  <div class="max-w-screen-2xl mx-auto flex items-center justify-between px-5 py-2 h-auto flex-wrap">

    <!-- Logo -->
    <%= link_to root_path, class: "text-xl sm:text-2xl font-black text-white/80 hover:text-white transition-colors whitespace-nowrap" do %>
      <h1>JoinJob</h1>
    <% end %>

    <!-- Buscador siempre visible si admin -->
    <% if current_user && current_user.has_role?(:admin) %>
      <div class="flex-grow mx-4 w-full sm:w-auto mt-2 sm:mt-0 order-3 sm:order-none">
        <%= search_form_for @ransack_courses, as: :courses_search, url: courses_path, class: "flex max-w-xl" do |f| %>
          <%= f.search_field :title_cont, placeholder: 'Find a course', autocomplete: :off, class: "flex-1 px-3 py-2 text-sm border border-white/30 rounded-l-lg bg-white/10 text-white placeholder-white/70 focus:outline-none focus:ring-2 focus:ring-white/50 focus:border-transparent" %>
          <%= f.submit 'Search', class: "px-4 py-2 text-sm font-medium text-yellow-600 bg-white rounded-r-lg hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-white/50 transition-colors cursor-pointer" %>
        <% end %>
      </div>
    <% end %>











    
    <!-- Botón Hamburguesa -->
    <div class="flex items-center sm:hidden">
      <button data-action="click->mobile-menu#toggleMenu" class="p-2 text-white hover:text-white/90 focus:outline-none ml-2">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
      </button>
    </div>

    <!-- Menú de usuario -->
    <div data-mobile-menu-target="menu"
      class="hidden sm:flex sm:items-center sm:space-x-4 sm:ml-4 mt-2 sm:mt-0 flex-col sm:flex-row w-full sm:w-auto sm:static absolute top-full left-0 bg-joinjob-yellow sm:bg-transparent px-5 sm:px-0 py-4 sm:py-0">

      <% if user_signed_in? %>
        <%= link_to 'Sign out',
          destroy_user_session_path,
          data: { turbo_method: :delete },
          class: "text-white bg-red-600 hover:bg-red-700 rounded-full font-medium text-sm px-4 py-2 text-center transition-colors shadow-md hover:shadow-lg w-full sm:w-auto" %>
      <% else %>
        <%= link_to 'Sign in',
          new_user_session_path,
          class: "text-yellow-600 bg-white hover:bg-gray-100 rounded-full font-medium text-sm px-4 py-2 text-center transition-colors shadow-md hover:shadow-lg w-full sm:w-auto" %>
      <% end %>

      <% if user_signed_in? %>
        <div class="flex justify-center items-center mt-2 sm:mt-0">
          <div class="relative">
            <div class="bg-neutral text-neutral-content w-12 h-12 rounded-full flex items-center justify-center text-xl font-semibold">
              <span>AI</span>
            </div>
            <span class="<%= current_user&.online? ? 'to-green-online' : 'to-gray-400' %> absolute bottom-0 right-0 bg-radial-[at_25%_25%] from-white block size-3.5 border border-white rounded-full"></span>
          </div>
        </div>
      <% end %>
    </div>
  </div>
</nav>
```

