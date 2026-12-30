RELEASE_TYPE: minor

:func:`~hypothesis.strategies.integers` now treats infinite bounds as
unbounded on that side: ``min_value=-math.inf`` and ``max_value=math.inf``
are equivalent to passing ``None``, instead of raising ``OverflowError``.
The opposite infinities, which would exclude every integer, now raise
:class:`~hypothesis.errors.InvalidArgument`.

Thanks to Khanhduy203 for this fix!
