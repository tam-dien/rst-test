.. file-id: 62423
.. generated: 2025-11-06T03:45:12.853895Z

Directive Stress Suite
======================

.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 480px
.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_26.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.

.. separator: 2

.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 240px
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_50.png
    :align: center
    :width: 50%

    Demo figure.

.. separator: 3

.. figure:: /images/fig_99.png
    :align: left
    :width: 75%

    Sample caption.
.. figure:: /images/fig_27.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. figure:: /images/fig_72.png
    :align: left
    :width: 50%

    Caption with *emphasis*.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. figure:: /images/fig_82.png
    :align: right
    :width: 480px

    Test only.
.. image:: /images/example_3.png
    :alt: icon
    :align: right
    :width: 75%
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Fusce nec tellus sed augue semper porta.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_93.png
    :align: right
    :width: 75%

    Test only.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.

.. separator: 2

.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_16.png
    :align: center
    :width: 480px

    Test only.

.. separator: 3

.. figure:: /images/fig_32.png
    :align: left
    :width: 240px

    Test only.
.. code-block:: python

    print('hello')
.. code-block:: text

    console.log("hello")
.. admonition:: Warning

