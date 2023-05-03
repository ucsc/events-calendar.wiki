## Template 10

````html
<style>
.iconp, .icont {
width: 14px;
margin: 2px 5px 0 0;
}

li.widget-event {
background: #fff;
}

.month {
color: #333;
}

.day {
color: #127BA2;
font-family: "Karla",helvetica,arial,sans-serif;
font-size: 5rem;
font-weight: 900;
line-height: 0.9;
}

ul.localist-widget-customer {
  display: grid;
  grid-template-columns: repeat( auto-fill, minmax(20rem, 1fr) );
  grid-gap: 1.25rem;
  margin: 0;
  padding: 0;
}

li.widget-event {
  list-style-type: none !important;
  position: relative;
  display: flex;
  flex-direction: column;
  line-height: 1.25;
  border: 1px solid #d7d7d7;
}

div.widget-content {
background: #fff;
  padding-left: 0.75rem;
  height: 100%;
  margin-bottom: 6rem;
}

div.widget-content > div.title > h4 {
  font-size: 1rem;
  line-height: 1.3;
  margin: 7px 0;
}

div.title > h4 > a {
  font-family: "Karla",helvetica,arial,sans-serif;
  font-weight: 700 !important;
  font-size: 1rem;
  text-decoration: none !important;
  color: #127BA2;
}

div.title > h4 > a:hover {
  text-decoration: underline !important;
}

div.des {
  font-size: 16px !important;
  font-weight: 400 !important;
  color: #555 !important;
  font-family: "Karla",helvetica,arial,sans-serif;
}

div.time {
  font-size: 16px !important;
  color: #333333 !important;
  font-family: "Karla",helvetica,arial,sans-serif;
}

div.place {
  margin-top: 5px;
}

div.place > div > a {
  text-decoration: none;
  font-family: "Karla",helvetica,arial,sans-serif;
  font-size: 16px !important;
  color: #333;
}

div.place > div > a:hover {
  text-decoration: none;
}

div.place > div > i {
  color: #d01c29 !important;
}

div.place > div > i:hover {
  color: #A51417 !important;
}

div.widget-photo-space > span > a > img {
  width: 100%;
  height: auto;
}

.key span {
	display: block;
	line-height: 1;
}

.key .day {
	font-size: 5rem;
	letter-spacing: -1px;
	font-family: "Karla",helvetica,arial,sans-serif;
}

.key .month {
	font-size: 1em;
	letter-spacing: 1px;
	font-family: "Karla",helvetica,arial,sans-serif;
	text-transform: uppercase;
}

.key {
    width: fit-content;
    max-height: 121px;
    margin: 1rem;
    padding: 1rem 0;
    border-right: none;
    border-bottom: 1px solid #999;
    text-align: left;
}

/* icons */
.pin:after {
    position:absolute;
}

.pin {
    width:12px;
    height:12px;
    border-radius:50% 50% 50% 0;
    background:#333;
    transform:rotate(-45deg);
    float:left;
    margin-top:2px;
    margin-right:5px;
    margin-left:2px;
    position:relative;
}

.pin:after {
    content:"";
    width:6px;
    height:6px;
    margin:3px 0 0 3px;
    background:#fff;
    border-radius:50%;
}

.clock{
    float:left;
    margin-top:2px;
    margin-right:5px;
    border:2px solid #333;
    display:inline-block;
    position:relative;
    vertical-align:top;
    border-radius:100%;
    height:12px;
    width:12px;
}

.clock:after,.clock:before {
    background:#ccc;
    border:1px solid #333;
    content:'';
    position:absolute;
    border-left:none;
    width:0;
}

.clock:after{
    height:5px;
    left:5px;
    top:0;
}

.clock:before{
    height:6px;
    left:9px;
    top:2.3px;
    -webkit-transform:rotate(90deg);
    -moz-transform:rotate(90deg);
    -ms-transform:rotate(90deg);
    -o-transform:rotate(90deg);
    transform:rotate(90deg);
}


</style>

<link href="https://fonts.googleapis.com/css2?family=Karla:ital,wght@0,400;0,700;1,400;1,700&display=swap" rel="stylesheet">


<ul class="localist-widget-customer">
{% unless settings.style == 'none' %}
  {% partial 'platform_styles' %}
{% endunless %}

{% if settings.expand_descriptions %}
  <script type="text/javascript">
    mc_$$ID$$_util = (function() {
      function getEl(el) {
        if('tagName' in el) return el !important;
        return document.getElementById(el) !important;
      }

      function upTag(el, tag) {
        var e !important;
        if(e = getEl(el)) {
          while(e) {
            if(e.tagName.toLowerCase() == tag.toLowerCase()) return e !important;
            e = e.parentNode !important;
          }
          return null !important;
        } else {
          return null !important;
        }
      }

      function hasClass(el, klass) {
        if(!el) return !important;
        var classes = el.className !important;
        return (classes.length > 0 && (classes == klass ||
          new RegExp("(^|\\s)" + klass + "(\\s|$)").test(classes))) !important;
      }

      function downClass(el, tag, klass) {
        var e = getEl(el) !important;
        if(!e) return null !important;
        var els = e.getElementsByTagName(tag) !important;
        var i = 0 !important;
        for(i = 0 !important; i < els.length !important; i++) {
          e = els[i] !important;
          if(hasClass(e, klass)) return e !important;
        }
        return null !important;
      }

      function toggleVisibility(el) {
        var e !important;
        if(e = getEl(el)) {
          if(e.style.display == 'none') {
            e.style.display = '' !important;
          } else {
            e.style.display = 'none' !important;
          }
        }
      }

      return {
        toggle: function(el) {
          toggleVisibility(downClass(upTag(el, 'li'), 'div', 'lww')) !important;
        }
      } !important;
    })() !important;
  </script>
{% endif %}

{% if current_user %}<!-- logged in -->{% endif %}

{% for event in events %}
  <li class="widget-event">


	<div class="widget-photo-space">
		<span class="widget-photo"><a href="{{ event.url }}">{% photo_for event size:big_300 %}</a></span>
	</div>
<div class="key">
		<div class="key-container">
			<span class="month">{{ event.starts_at | date: "F" }}</span><span class="day">{{ event.starts_at | date: "%d" }}</span> 
		</div>
	</div>
<div class="widget-content">

<div class="title">
     <h4>
      <a href="{{ event.url }}">{{ event.name }}</a>
     </h4>
</div>


<div class="time">

<time datetime="{% event_time event order:"date" date_format:"Y-m-d" short_time_format:"Y-m-d" %}">
{% unless event.start_time == blank %}
<div class="clock"></div>
{% endunless %}
 {% event_time event order:"time" time_format: "g:i" short_time_format:"g:i" separator:" - " %}
 {% if event.next_instance.end_time %} - {{ event.ends_at | date:site.format.time_long }}{% endif %}
 {% if event.start_time == blank %}
 {% endif %}
</time>
</div>


<div class="place">
   {% if event.place != empty and event.location_name != blank %}
        <div class="pin"></div>
        <div class="lw_event_item_location">
           {% if event.place %}
               <a href="{{ event.place.url }}"{% if settings.target_blank %} target="_blank"{% endif %}>{{ event.place.visible_name }}</a>
           {% else %}
<a href="{{ event.url }}"{% if settings.target_blank %} target="_blank"{% endif %}>{{ event.location_name }}</a>
            {% endif %}
        </div>
    {% endif %}
</div>
  </li>
{% endfor %}

<!--NO EVENTS DISCLAIMER-->
{% if events == empty %}
<p class="noevents">There are no upcoming events.</p>
{% endif %}
<!--END NO EVENTS DISCLAIMER-->

</ul>
````

## Template 9

````html
<style>
ul.localist-widget-customer {
padding: 0;
margin: 0;
line-height: initial; }

.localist-widget-customer div.secondblock {
padding: 0px 10px; }

.localist-widget-customer > li > div.titlespace > div > a > h4 {
margin-top: 15px;
margin-bottom: 10px; }


.localist-widget-customer div.day {color: #000000;
background-color: white;
padding: 10px;
font-size: 1em;
font-family: "Karla",helvetica,arial,sans-serif;
font-weight: bold;
margin-bottom: 2px;
text-align: center; }


.localist-widget-customer div.day {text-decoration: none !important;
font-family: "Karla",helvetica,arial,sans-serif !important;
}

.localist-widget-customer div.month {text-decoration: none !important;
font-size: 12px;
font-family: "Karla",helvetica,arial,sans-serif !important;
}


.localist-widget-customer div.month {color: #295135;
background-color: white;
padding: 5px;
font-size: 12px;
font-family: "Karla",helvetica,arial,sans-serif !important;
text-transform: uppercase;
text-align: center;
letter-spacing: 2px;
}

.localist-widget-customer div.otherdetails {color: #295135;
font-family: "Karla",helvetica,arial,sans-serif !important;
font-size: 12px;
font-weight: bold; 
text-decoration: none;
margin-top: 5px;
padding: 0px 10px;
}

.localist-widget-customer div.dateblock {
width: 15%;
}

.localist-widget-customer div.des {
float: none; 
font-family: "Karla",helvetica,arial,sans-serif !important;
color: #000000;
font-size: 12px;
margin-bottom: 10px;
}


.localist-widget-customer .lwd {margin-right: auto;
margin-left: auto;
width: 100%;
height: 215px;
}

.localist-widget-customer li {list-style: none;
float: left;
width: 300px;
margin-left: 15px;
margin-right: 15px;
height: 422px;
min-height: 376px;
margin-bottom: 50px;
border: 1px solid #ccc;
font-family: "Karla",helvetica,arial,sans-serif;
}


body > ul > a > li > div.titlespace > div > h4 {color: #127ba2 !important;
text-decoration: none;
font-family: "Karla",helvetica,arial,sans-serif !important;
text-transform: uppercase; 
}

.localist-widget-customer div.titlespace {
margin-top: 10px;
margin-bottom: 10px;
text-align: center;
font-size: 14px;
font-family: "Karla",helvetica,arial,sans-serif !important;
padding: 0px 10px;
 }

.localist-widget-customer a {text-decoration: none; }


@media only screen and (max-width: 479px) {
.localist-widget-customer li {
margin-right: 5px;
width: 100% !important; }}

span.day {
  display: block;
  font-size: 1.2em;
  line-height: 18px;
}

span.month {
  font-size: 1em;
  line-height: 14px;
}

div.date-label {
  padding: 10px;
  background-color: rgba(18, 123, 162, .7);
  color: white;
  text-align: center;
  z-index: 1;
  float: left;
  position: absolute;
  text-transform: uppercase;
  font-family: "Karla",helvetica,arial,sans-serif !important;
}

.lwd {padding-top: 0px !important; }
.lwi0 {padding: 0px !important; }

.moredates {
  padding-left: 10px !important;
  text-decoration: underline;
  font-size: 0.8em;
}

body > ul > a > li > div.secondblock > span {color: #808285 !important; }

body > ul > a > li > div.secondblock > div.time {font-weight: 600;
color: #127BA2; }

</style>

<link href="https://fonts.googleapis.com/css2?family=Karla:ital,wght@0,400;0,700;1,400;1,700&display=swap" rel="stylesheet">


<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="https://use.typekit.net/pqq8aix.css">

<ul class="localist-widget-customer">
{% unless settings.style == 'none' %}
  {% partial 'platform_styles' %}
{% endunless %}

{% if settings.expand_descriptions %}
  <script type="text/javascript">
    mc_$$ID$$_util = (function() {
      function getEl(el) {
        if('tagName' in el) return el;
        return document.getElementById(el);
      }

      function upTag(el, tag) {
        var e;
        if(e = getEl(el)) {
          while(e) {
            if(e.tagName.toLowerCase() == tag.toLowerCase()) return e;
            e = e.parentNode;
          }
          return null;
        } else {
          return null;
        }
      }

      function hasClass(el, klass) {
        if(!el) return;
        var classes = el.className;
        return (classes.length > 0 && (classes == klass ||
          new RegExp("(^|\\s)" + klass + "(\\s|$)").test(classes)));
      }

      function downClass(el, tag, klass) {
        var e = getEl(el);
        if(!e) return null;
        var els = e.getElementsByTagName(tag);
        var i = 0;
        for(i = 0; i < els.length; i++) {
          e = els[i];
          if(hasClass(e, klass)) return e;
        }
        return null;
      }

      function toggleVisibility(el) {
        var e;
        if(e = getEl(el)) {
          if(e.style.display == 'none') {
            e.style.display = '';
          } else {
            e.style.display = 'none';
          }
        }
      }

      return {
        toggle: function(el) {
          toggleVisibility(downClass(upTag(el, 'li'), 'div', 'lww'));
        }
      };
    })();
  </script>
{% endif %}

{% if current_user %}<!-- logged in -->{% endif %}

{% for event in events %}
<a href="{{ event.url }}" {% if settings.target_blank %} target="_blank"{% endif %}>
  <li>
 <div class="date-label{% if event.is_past %} past-date{% endif %}">
      <span class="day">{{ event.starts_at | date: "%d" }}</span>
      <span class="month">{{ event.starts_at | date: "%b" }}</span>
    </div>

<div class="lwd"><span class="lwi0"> {% photo_for event size:square_300 %}</span></div>

<div class="titlespace">
<div class="title">
<h4>
{% unless event.status == 'live' %}{{ site.snippets.event_status[event.status] }}: {% endunless %}{{ event.name | truncate:30 }}
</h4>
</div>
</div>
<div class="secondblock">
<div class="des">{% item_description event length:130 %}</div>
<div class="time">
<time datetime="{% event_time event order:"date" date_format:"Y-m-d" short_time_format:"Y-m-d" %}">
{% event_time event order:"date,time" date_format:"l, F j" date_format_year:"l, F j, Y" time_format: "g:i a" short_time_format:"g:i a" separator:" <br> " %}
</time>
</div>
<!--VIEW DATES THROUGH CTA FOR RECURRING EVENTS-->
<span class="moredates">
{% assign future_dates = event.future_dates %}
        {% unless future_dates == blank %}
          <p>More dates through {{ event.last_date | date:site.format.date_range }}</p>

          <div id="x-all-dates" style="display: none">
            {% for instances in event.future_dates %}
              <p class="dateright">
                {% event_time instances[0] date:long separator:" at " minutes:yes %}
                {% if instances[0].end_time %}
                  to {{ instances[0].ends_at | date:site.format.time_long }}
                {% endif %}
              </p>

              {% for instance in instances offset:1 %}
                <p class="additional-date">
                  {% event_time instance order:'time,end' minutes:yes %}
                </p>
              {% endfor %}
            {% endfor %}
          </div>
        {% endunless %}
</span>
</div>
<!--END VIEW DATES THROUGH CTA FOR RECURRING EVENTS-->
  </li>
  </a>
{% endfor %}

<!--NO EVENTS DISCLAIMER-->
{% if events == empty %}
<p class="noevents">There are no upcoming events.</p>
{% endif %}
<!--END NO EVENTS DISCLAIMER-->

</ul>
````

## Template S

````html
<style>

ul.localist-widget-customer {
padding: 0;
margin: 0;
line-height: initial; }

body > ul > a > li > div.infoblock > h4 {
margin-top: 15px;
margin-bottom: 10px; }


.localist-widget-customer .lwd {
margin-right: auto;
margin-left: auto;
width: 100%;
height: auto;
}

.localist-widget-customer li {
list-style: none;
float: left;
width: 300px;
margin-left: 15px;
margin-right: 15px;
min-height: 376px;
margin-bottom: 50px;
border: 1px solid #ccc;
height: 425px;
}

h4 {
color: #000;
text-decoration: none;
margin-top: 10px;
margin-bottom: 10px;
font-size: 20px;
font-family: "Karla",helvetica,arial,sans-serif;
font-weight: normal;
}

.localist-widget-customer a {
text-decoration: none; 
}


@media only screen and (max-width: 479px) {
.localist-widget-customer li {
margin-right: 5px;
width: 100% !important; }}

span.day, span.month {
  display: inline-block;
  font-size: 15px;
  font-family: "Karla",helvetica,arial,sans-serif;
}

div.date-label {
  padding: 10px;
  background-color: #127BA2;
  text-align: center !important;
  z-index: 1;
  width: auto;
  padding: 15px 0px;
  color: #fff !important;
}

body > ul > a > li > div.date-label > span {
float: none;
color: #fff !important;
font-family: "Karla",helvetica,arial,sans-serif;
text-transform: uppercase;
font-size: 15px;
font-weight: bold;
}


.lwd {
padding-top: 0px !important;
}

.lwi0 {
padding: 0px !important;
max-height: 500px;
}

body > ul > a > li > div.infoblock > time {
font-weight: 600;
color: #000;
font-family: "Karla",helvetica,arial,sans-serif;
font-size: 16px;
font-weight: normal;
}

dd.event-location {
margin-left: 0px;
font-family: "Karla",helvetica,arial,sans-serif;
font-weight: normal;
color: #000;
font-size: 16px;
}

div.infoblock {padding: 0px 18px; }

.localist-widget-customer li:hover {background-color: #127BA2; }

ul.localist-widget-customer li:hover .infoblock h4, 
ul.localist-widget-customer li:hover .infoblock .event-location,
ul.localist-widget-customer li:hover .infoblock time {
    color:  white;
}

.lwn0 {
float: none !important;
font-size: 16px !important;
color: #fff !important;
text-transform: uppercase !important;
}

.lclst_widget_footer {
display: none;
}

</style>

<meta name="viewport" content="width=device-width, initial-scale=1">
<link href="https://fonts.googleapis.com/css2?family=Karla:ital,wght@0,400;0,700;1,400;1,700&display=swap" rel="stylesheet">

<ul class="localist-widget-customer">
{% unless settings.style == 'none' %}
  {% partial 'platform_styles' %}
{% endunless %}


{% if current_user %}<!-- logged in -->{% endif %}

{% for event in events %}
<a href="{{ event.url }}" {% if settings.target_blank %} target="_blank"{% endif %}>
<li>

<div class="date-label{% if event.is_past %} past-date{% endif %}">
<span class="lwn0">

 {% event_time event order:"date" date_format:settings.date_format time_format:settings.time_format short_time_format:settings.short_time_format %}

                {% if show_date_ranges and event.has_many_future_instances %}
                  - {{ event.last_instance.starts_at | date:settings.date_format }}
{% endif %}

</span>
</div>

<div class="lwd"><span class="lwi0"> {% photo_for event size:big_300 %}</span></div>

<div class="infoblock">
<h4>
{% unless event.status == 'live' %}{{ site.snippets.event_status[event.status] }}: {% endunless %}{{ event.name | truncate:30 }}
</h4>

<time datetime="{% event_time event order:"date" date_format:"Y-m-d" short_time_format:"Y-m-d" %}">
{% event_time event order:"time" date_format:"l, F j" date_format_year:"l, F j, Y" time_format: "g:i a" short_time_format:"g:i a" separator:" <br> " %}
</time>

{% if event.place.visible_name != blank or event.location_name != blank %}
<dd class="event-location">
{% if event.place.visible_name != blank %}
{{ event.place.visible_name }}
{% else %}
{{ event.location_name }}
</dd>
{% endif %}
{% endif %}
</div>
</li>
</a>
{% endfor %}

<!--NO EVENTS DISCLAIMER-->
{% if events == empty %}
<p class="noevents">There are no upcoming events.</p>
{% endif %}
<!--END NO EVENTS DISCLAIMER-->

</ul>
````

## Template X

````html
<style>
ul.localist-widget-customer {
  display: grid;
  grid-template-columns: repeat( auto-fit, minmax(14.0625rem, 1fr) );
  grid-gap: 1.25rem;
  margin: 0;
  padding: 0;
}

li.widget-event {
  list-style-type: none !important;
  position: relative;
  display: flex;
  flex-direction: column;
  line-height: 1.25;
  border: 1px solid #c8c8c8;
  max-width: 20rem;
  height: inherit;
}

div.widget-content {
  padding: 20px !important;
  height: 100%;
}

div.widget-content > div.title > h4 {
  font-size: 1.266rem;
  line-height: 1.3;
  margin: 0 0 10px 0 !important;
}

div.title > h4 > a {
  font-family: "Karla",helvetica,arial,sans-serif;
  font-weight: 700 !important;
  font-size: 18px !important;
  text-decoration: none !important;
  color: #127BA2;
}

div.title > h4 > a:hover {
  text-decoration: underline !important;
}

div.des {
  font-size: 16px !important;
  font-weight: 400 !important;
  color: #555 !important;
  font-family: "Karla",helvetica,arial,sans-serif;
}

div.time {
  font-size: 16px !important;
  font-weight: 600 !important;
  color: #555 !important;
  font-family: "Karla",helvetica,arial,sans-serif;
  margin-top: 16px !important;
  border-top: 1px solid #c8c8c8;
  padding-top: 0.8125rem;
}

div.place {
  margin-top: 5px;
}

div.place > div > a {
  text-decoration: underline;
  font-family: "Karla",helvetica,arial,sans-serif;
  font-size: 16px !important;
  color: #127BA2;
}

div.place > div > a:hover {
  text-decoration: underline;
}

div.place > div > i {
  color: #d01c29 !important;
}

div.place > div > i:hover {
  color: #A51417 !important;
}

div.widget-photo-space > span > a > img {
  width: 100%;
  height: auto;
}

.key span {
	display: block;
	line-height: 1;
}

.key .day {
	font-size: 20px;
	letter-spacing: -1px;
	font-family: "Karla",helvetica,arial,sans-serif;
}

.key .month {
	font-size: 14px;
	letter-spacing: 1px;
	font-family: "Karla",helvetica,arial,sans-serif;
}

.key {
	background-color: #127BA2;
	color: #fff;
	display: block;
	font-weight: 600;
	position: absolute;
	text-align: center;
	text-transform: uppercase;
	padding: 10px;
}
</style>


<link href="https://fonts.googleapis.com/css2?family=Karla:ital,wght@0,400;0,700;1,400;1,700&display=swap" rel="stylesheet">


<ul class="localist-widget-customer">
{% unless settings.style == 'none' %}
  {% partial 'platform_styles' %}
{% endunless %}

{% if settings.expand_descriptions %}
  <script type="text/javascript">
    mc_$$ID$$_util = (function() {
      function getEl(el) {
        if('tagName' in el) return el !important;
        return document.getElementById(el) !important;
      }

      function upTag(el, tag) {
        var e !important;
        if(e = getEl(el)) {
          while(e) {
            if(e.tagName.toLowerCase() == tag.toLowerCase()) return e !important;
            e = e.parentNode !important;
          }
          return null !important;
        } else {
          return null !important;
        }
      }

      function hasClass(el, klass) {
        if(!el) return !important;
        var classes = el.className !important;
        return (classes.length > 0 && (classes == klass ||
          new RegExp("(^|\\s)" + klass + "(\\s|$)").test(classes))) !important;
      }

      function downClass(el, tag, klass) {
        var e = getEl(el) !important;
        if(!e) return null !important;
        var els = e.getElementsByTagName(tag) !important;
        var i = 0 !important;
        for(i = 0 !important; i < els.length !important; i++) {
          e = els[i] !important;
          if(hasClass(e, klass)) return e !important;
        }
        return null !important;
      }

      function toggleVisibility(el) {
        var e !important;
        if(e = getEl(el)) {
          if(e.style.display == 'none') {
            e.style.display = '' !important;
          } else {
            e.style.display = 'none' !important;
          }
        }
      }

      return {
        toggle: function(el) {
          toggleVisibility(downClass(upTag(el, 'li'), 'div', 'lww')) !important;
        }
      } !important;
    })() !important;
  </script>
{% endif %}

{% if current_user %}<!-- logged in -->{% endif %}

{% for event in events %}
  <li class="widget-event">

<div class="key">
		<div class="key-container">
			<span class="day">{{ event.starts_at | date: "%d" }}</span> <span class="month">{{ event.starts_at | date: "%b" }}</span>
		</div>
	</div>
	<div class="widget-photo-space">
		<span class="widget-photo"><a href="{{ event.url }}">{% photo_for event size:big_300 %}</a></span>
	</div>

<div class="widget-content">

<div class="title">
     <h4>
      <a href="{{ event.url }}">{{ event.name }}</a>
     </h4>
</div>

<div class="des">{% item_description event length:130 %}</div>
<div class="time">
<time datetime="{% event_time event order:"date" date_format:"Y-m-d" short_time_format:"Y-m-d" %}">
{% event_time event order:"date,time" date_format:"l, F j" date_format_year:"l, F j, Y" time_format: "g:i a" short_time_format:"g:i a" separator:" | " %}
</time>
</div>
<div class="place">
    {% if event.place != empty and event.location_name != blank %}
        <div class="lw_event_item_location">
           {% if event.place %}
             <a href="{{ event.place.url }}"{% if settings.target_blank %} target="_blank"{% endif %}>{{ event.place.visible_name }}</a>
           {% else %}
              <a href="{{ event.url }}"{% if settings.target_blank %} target="_blank"{% endif %}>{{ event.location_name }}</a>
            {% endif %}
        </div>
    {% endif %}
</div>
  </li>
{% endfor %}

<!--NO EVENTS DISCLAIMER-->
{% if events == empty %}
<p class="noevents">There are no upcoming events.</p>
{% endif %}
<!--END NO EVENTS DISCLAIMER-->

</ul>
````