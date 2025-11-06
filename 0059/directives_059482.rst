.. file-id: 59482
.. generated: 2025-11-06T03:45:12.074840Z

Directive Stress Suite
======================

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: json

    { "k": "v" }
.. admonition:: Note

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_93.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.

.. separator: 9

.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_1.png
    :alt: icon
    :align: left
    :width: 240px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 240px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.

.. separator: 9

.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 50%
.. figure:: /images/fig_46.png
    :align: left
    :width: 75%

    Test only.
.. figure:: /images/fig_82.png
    :align: left
    :width: 50%

    Test only.

.. separator: 8

.. figure:: /images/fig_90.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 240px
.. figure:: /images/fig_98.png
    :align: left
    :width: 50%

    Demo figure.
.. figure:: /images/fig_75.png
    :align: right
    :width: 480px

    Demo figure.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 1

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_60.png
    :align: left
    :width: 480px

    Test only.

.. separator: 3

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
