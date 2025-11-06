.. file-id: 18348
.. generated: 2025-11-06T03:45:04.334316Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_29.png
    :align: left
    :width: 120px

    Caption with *emphasis*.

.. separator: 8

.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 480px
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_67.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. code-block:: python

    print('hello')
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 50%
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 480px
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 50%
.. figure:: /images/fig_21.png
    :align: center
    :width: 480px

    Sample caption.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: json

    { "k": "v" }

.. separator: 4

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
