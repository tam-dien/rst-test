.. file-id: 7606
.. generated: 2025-11-06T03:45:02.341939Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_21.png
    :align: center
    :width: 480px

    Test only.

.. separator: 6

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 240px
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_12.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. code-block:: text

    console.log("hello")

.. separator: 3

.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 120px
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_23.png
    :align: right
    :width: 50%

    Performance case.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. image:: /images/example_1.png
    :alt: example
    :align: right
    :width: 240px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")

.. separator: 4

.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_39.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.

.. separator: 10

.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 240px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. figure:: /images/fig_86.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 240px
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_25.png
    :align: left
    :width: 50%

    Sample caption.

.. separator: 5
