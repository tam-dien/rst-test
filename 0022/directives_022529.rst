.. file-id: 22529
.. generated: 2025-11-06T03:45:05.048015Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_82.png
    :align: center
    :width: 75%

    Caption with *emphasis*.

.. separator: 5

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_89.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. figure:: /images/fig_59.png
    :align: center
    :width: 120px

    Performance case.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 120px
.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. figure:: /images/fig_18.png
    :align: right
    :width: 480px

    Sample caption.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: text

    console.log("hello")
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 240px
.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_45.png
    :align: left
    :width: 75%

    Demo figure.

.. separator: 6

.. figure:: /images/fig_31.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. figure:: /images/fig_95.png
    :align: center
    :width: 120px

    Test only.

.. separator: 5

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 2

.. figure:: /images/fig_38.png
    :align: right
    :width: 240px

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. figure:: /images/fig_52.png
    :align: left
    :width: 240px

    Test only.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
