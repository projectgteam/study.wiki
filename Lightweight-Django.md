### Chapter 3

* slug
 * [stackoverflow 질의](http://stackoverflow.com/questions/427102/what-is-a-slug-in-django)
 * Slug is a newspaper term. A slug is a short label for something, containing only letters, numbers, underscores or hyphens. They’re generally used in URLs.

* regex placeholder
 * url(r'^(?P<slug>[\w./-]+)/$', page, name='page')
  * [공식 문서 링크](https://docs.python.org/2/library/re.html)
  * 매칭된 string을 slug 변수로 reference 가능

* {% now 'Y' %}
 * 현재 시간 (연도) 표기

### Chapter 4

* Mac에서 postgresql 서버 시작 명령어
 * pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
* python3 validator style

```python    
def validate_end(self, value):
        end_date = value
        new = not self.instance
        changed = self.instance and self.instance.end != end_date
        if (new or changed) and (end_date < date.today()):
            msg = _('End date cannot be in the past.')
            raise serializers.ValidationError(msg)
        return value```