RELEASE_TYPE: patch

This patch fixes :func:`~hypothesis.strategies.times` to handle its
``timezones`` argument as documented, like
:func:`~hypothesis.strategies.datetimes`: passing ``timezones=None``
now generates naive times instead of raising ``AttributeError``, and
passing a non-strategy value raises
:class:`~hypothesis.errors.InvalidArgument` with an explanatory message.

Thanks to Khanhduy203 for this fix!
