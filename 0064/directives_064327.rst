.. file-id: 64327
.. generated: 2025-11-06T03:45:13.355322Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. code-block:: yaml

    key: value

.. separator: 3

.. code-block:: python

    print('hello')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 120px
.. code-block:: python

    print('hello')
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 480px

.. separator: 8

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 5

.. figure:: /images/fig_73.png
    :align: right
    :width: 480px

    Test only.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_33.png
    :align: left
    :width: 75%

    Demo figure.

.. separator: 8

.. code-block:: bash

    echo hello

.. separator: 7

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 120px
.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 240px
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
