.. file-id: 53570
.. generated: 2025-11-06T03:45:10.721899Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 240px
.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_23.png
    :align: right
    :width: 120px

    Test only.
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 120px
.. figure:: /images/fig_52.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. figure:: /images/fig_71.png
    :align: right
    :width: 120px

    Sample caption.

.. separator: 8

.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 75%
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 75%

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 240px
.. code-block:: toml

    a = 1
b = 2

.. separator: 2

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 120px
.. code-block:: text

    console.log("hello")

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. code-block:: json

    { "k": "v" }
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 120px

.. separator: 6

.. figure:: /images/fig_55.png
    :align: left
    :width: 480px

    Test only.

.. separator: 9

.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. code-block:: python

    print('hello')
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 50%
.. admonition:: FYI

