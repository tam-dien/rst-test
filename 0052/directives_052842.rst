.. file-id: 52842
.. generated: 2025-11-06T03:45:10.596406Z

Directive Stress Suite
======================

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. code-block:: python

    print('hello')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 480px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_59.png
    :align: left
    :width: 50%

    Demo figure.

.. separator: 9

.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 50%
.. code-block:: text

    console.log("hello")
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. figure:: /images/fig_90.png
    :align: left
    :width: 240px

    Performance case.
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 120px
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.

.. separator: 5

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 480px
.. figure:: /images/fig_73.png
    :align: right
    :width: 50%

    Sample caption.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_83.png
    :align: center
    :width: 240px

    Test only.
.. figure:: /images/fig_76.png
    :align: right
    :width: 240px

    Demo figure.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 480px
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: toml

    a = 1
b = 2

.. separator: 2

.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 120px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. figure:: /images/fig_59.png
    :align: center
    :width: 120px
