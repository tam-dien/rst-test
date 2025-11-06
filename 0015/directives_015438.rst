.. file-id: 15438
.. generated: 2025-11-06T03:45:03.750903Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 75%
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 75%
.. code-block:: bash

    echo hello
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_31.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.

.. separator: 9

.. figure:: /images/fig_41.png
    :align: right
    :width: 480px

    Demo figure.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 8

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_37.png
    :align: left
    :width: 240px

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_62.png
    :align: center
    :width: 50%

    Test only.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 75%
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. no_such::
    option1: value
   bad_indent_option: oops
