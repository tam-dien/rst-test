.. file-id: 63750
.. generated: 2025-11-06T03:45:13.219613Z

Directive Stress Suite
======================

.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 480px
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_30.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_92.png
    :align: right
    :width: 50%

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. code-block:: yaml

    key: value

.. separator: 1

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_30.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. figure:: /images/fig_53.png
    :align: center
    :width: 50%

    Test only.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 480px
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. image:: /images/example_9.png
    :alt: figure
    :align: left
    :width: 120px
.. code-block:: python

    print('hello')
