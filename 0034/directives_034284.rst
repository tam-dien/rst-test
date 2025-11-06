.. file-id: 34284
.. generated: 2025-11-06T03:45:07.294937Z

Directive Stress Suite
======================

.. figure:: /images/fig_16.png
    :align: left
    :width: 50%

    Demo figure.
.. code-block:: python

    print('hello')

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 4

.. figure:: /images/fig_57.png
    :align: right
    :width: 480px

    Performance case.

.. separator: 6

.. figure:: /images/fig_93.png
    :align: left
    :width: 50%

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 50%

.. separator: 10

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. figure:: /images/fig_74.png
    :align: center
    :width: 240px

    Performance case.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. figure:: /images/fig_61.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_34.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.

.. separator: 1

.. figure:: /images/fig_98.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 6

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. note::

    Curabitur sodales ligula in libero.

.. separator: 3

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: json

    { "k": "v" }
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 5

.. code-block:: json

    { "k": "v" }
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 480px
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 50%
