---
ref: 2014-08-12-Liquid-in-Jekyll
lang: en
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "Practical Examples of Liquid in Jekyll"
subtitle: "Adding programmatic logic with Liquid scripts on GitHub Pages to dynamically generate pages!"
---

Officially, Liquid is a templating language. Jekyll page templates support embedding the [Liquid](http://docs.shopify.com/themes/liquid-documentation/basics/) templating language to achieve much more powerful effects. Below, I'll use several snippets from this website's own source code to introduce some [advanced usages of Liquid (click here to view all)](https://github.com/Shopify/liquid/wiki/Liquid-for-Designers).

**Since escaping Liquid in Jekyll-rendered pages is quite a hassle, I've inserted square brackets inside the Liquid delimiters in all the code snippets below.**

## 1. Counting Posts per Category

    {[% for category in site.categories %]}
      <a href="{[{ site.baseurl }]}tags.html#{[{ category | first }]}">
      <div class="TagListStyle">
        {[{ category | first }]}<!--({[{ category | last | size }]})-->
      </div></a>
    {[% endfor %]}

This is a fairly common pattern: while iterating over `site.categories`, you get the category name with `{[{ category | first }]}` and the number of posts in that category with `{[{ category | last | size }]}`.

## 2. Counting Posts per Month

    {[% assign count = 0 %]}
    {[% for post in site.posts %]}
      {[% if forloop.first %]}
        {[% capture saved_month %]}{[{ post.date | date: "%Y-%m" }]}
        {[% endcapture %]}
        {[% assign count = 1 %]}
      {[% else %]}
        {[% capture this_month %]}{[{ post.date | date: "%Y-%m" }]}
        {[% endcapture %]}
        {[% if this_month == saved_month %]}
          {[% assign count = count | plus: 1 %]}
        {[% else %]}
            <a href="{[{ site.baseurl }]}times.html#{[{ saved_month }]}">
            <div class="DateListStyle">
              {[{ saved_month }]}<!--({[{ count }]})-->
            </div></a>
          {[% assign count = 1 %]}
          {[% capture saved_month %]}{[{ post.date | date: "%Y-%m" }]}
          {[% endcapture %]}
        {[% endif %]}
      {[% endif %]}

      {[% if forloop.last %]}
            <a href="{[{ site.baseurl }]}times.html#{[{ saved_month }]}">
            <div class="DateListStyle">
              {[{ saved_month }]}<!--({[{ count }]})-->
            </div></a>
      {[% endif %]}
    {[% endfor %]}

Here we use two ways to define variables: `assign` and `capture`. `assign` assigns a value you specify directly to a variable, whereas `capture` makes it easy to assign system-provided parameters or computed output to a variable. Referencing either kind of variable is equally simple—just wrap it in curly braces.

This is a custom processing loop I wrote myself, taking advantage of the fact that `site.posts` is ordered from newest to oldest—meaning any two adjacent posts will either have the same date or go from newer to older.

The snippet uses the `count` variable as a counter: `{[% assign count = 1 %]}` sets its initial value, and `{[% assign count = count | plus: 1 %]}` increments `count` by 1. The rest is just standard loop and conditional branching logic.

## 3. Listing Posts Grouped by Month

    {[% assign count = 0 %]}
    {[% for post in site.posts %]}
      {[% if forloop.first %]}
        {[% capture saved_month %]}{[{ post.date | date: "%Y-%m" }]}
        {[% endcapture %]}
        {[% assign count = 1 %]}
            <div class="OutlineBorder">
      {[% else %]}
        {[% capture this_month %]}{[{ post.date | date: "%Y-%m" }]}
        {[% endcapture %]}
        {[% if this_month == saved_month %]}
          {[% assign count = count | plus: 1 %]}
        {[% else %]}

              <a name="{[{ saved_month }]}"><h1>MONTH: {[{ saved_month }]}
               ( {[{ count }]} )</h1></a>
              <div class="InlineBorder">
          {[% for post2 in site.posts %]}
            {[% capture this_month2 %]}{[{ post2.date | date: "%Y-%m" }]}
            {[% endcapture %]}
            {[% if this_month2 == saved_month %]}
              <a href="{[{ post2.url }]}">
              {[{ post2.date | date: "%b %d, %Y" }]} - {[{ post2.title }]}
              </a><br>
            {[% endif %]}
          {[% endfor %]}
              </div>
            </div>
            <div class="spaceline"></div>
          {[% assign count = 1 %]}
          {[% capture saved_month %]}{[{ post.date | date: "%Y-%m" }]}
          {[% endcapture %]}
            <div class="OutlineBorder">
        {[% endif %]}
      {[% endif %]}

      {[% if forloop.last %]}
              <a name="{[{ saved_month }]}"><h1>MONTH: {[{ saved_month }]}
               ( {[{ count }]} )</h1></a>

              <div class="InlineBorder">
          {[% for post2 in site.posts %]}
            {[% capture this_month2 %]}{[{ post2.date | date: "%Y-%m" }]}
            {[% endcapture %]}
            {[% if this_month2 == saved_month %]}
              <a href="{[{ post2.url }]}">
              {[{ post2.date | date: "%b %d, %Y" }]}
               - {[{ post2.title }]}</a><br>
            {[% endif %]}
          {[% endfor %]}
              </div>
            </div>
            <div class="spaceline"></div>
      {[% endif %]}
    {[% endfor %]}

There aren't really any extra tricks here: it first counts the number of posts per month for the heading, then loops through `site.posts` again to output all posts matching that month. Since the final output is a static webpage, optimizing the computation isn't all that critical—as long as it gets the job done.

## 4. Designing Homepage Post Pagination

Since Jekyll only supports pagination on the homepage `index` page, if you don't want the hassle, just paginate the homepage. That said, adding pagination to any arbitrary page isn't actually that hard—you can just use JavaScript to filter posts based on the URL. I'll write about that in detail in a future site renovation report.

To enable pagination on the homepage, first define the `paginate` field in `_config.yml`—for example, if you want 5 posts per page, write `paginate: 5`.

    {[% for post in paginator.posts %]}
      <div class="OutlineBorder">
        <a href="{[{ post.url }]}" target="_parent"><h1>{[{ post.title }]}
        </h1></a>
        <div class="InlineBorder">{[{ post.date | date: "%b %d, %Y" }]}
        <br><br>{[{ post.content | truncatewords:5 }]}</div>
      </div>
      <div class="spaceline"></div>
    {[% endfor %]}

    <!-- Add paginator button here -->
    {[% if paginator.previous_page_path == nil %]}
      <div class="PageButtonDisable">First</div>
      <div class="PageButtonDisable">Previous</div>
    {[% else %]}
      {[% if paginator.page == 1 %]}
        <div class="PageButtonDisable">First</div>
      {[% else %]}
        <a href="{[{ site.baseurl }]}"><div class="PageButton">First</div></a>
      {[% endif %]}
      <a href="{[{ paginator.previous_page_path }]}"><div class="PageButton">
      Previous</div></a>
    {[% endif %]}
      {[{ paginator.page }]} / {[{ paginator.total_pages }]}
    {[% if paginator.next_page_path == nil %]}
      <div class="PageButtonDisable">Next</div>
      <div class="PageButtonDisable">Last</div>
    {[% else %]}
      <a href="{[{ paginator.next_page_path }]}"><div class="PageButton">
      Next</div></a>
      {[% if paginator.page == paginator.total_pages %]}
        <div class="PageButtonDisable">Last</div>
      {[% else %]}
        <a href="{[{ site.baseurl }]}page{[{ paginator.total_pages }]}">
        <div class="PageButton">Last</div></a>
      {[% endif %]}
    {[% endif %]}

Implementing pagination comes down to using the `paginator` object enabled via `_config.yml`. Iterating over `paginator.posts` gives you the list of posts Jekyll has assigned to the current page.

I used a neat little trick here: for the "FIRST" button link, I used `{[{ site.baseurl }]}`, which points to the site's base URL (i.e., the homepage); for the "LAST" button link, I used `{[{ site.baseurl }]}page{[{ paginator.total_pages }]}`, which points to the URL of the final page (following Jekyll's default pagination URL convention).
