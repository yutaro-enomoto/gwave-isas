---
title: Members
nav:
  order: 40
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Members

Our students come from universities including the University of Tokyo, Hosei University, and Gakushuin University.

東京大学、法政大学、学習院大学などから学生を受け入れています。

{% include section.html %}

{% include list.html data="members" component="portrait" filter="role == 'faculty-staff' and group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'postdoc' and group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'phd' and group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'master' and group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'undergrad' and group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'engineer' and group != 'alum'" %}

## Alumni -- 旧メンバー

{% include list.html data="members" component="portrait" filter="group == 'alum'" style="small" %}

and 7+ former master's students<br>
ほか、修士課程修了生 7名以上
{:.center}
