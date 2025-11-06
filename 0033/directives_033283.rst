.. file-id: 33283
.. generated: 2025-11-06T03:45:07.112137Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_35.png
    :align: center
    :width: 75%

    Sample caption.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_14.png
    :align: left
    :width: 75%

    Test only.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_42.png
    :align: right
    :width: 75%

    Sample caption.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_81.png
    :align: right
    :width: 120px

    Performance case.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_6.png
    :alt: example
    :align: center
    :width: 480px
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_36.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 7

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_47.png
    :align: right
    :width: 75%

    Sample caption.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_94.png
    :align: center
    :width: 50%

    Demo figure.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 4

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: yaml

    key: value

.. separator: 7

.. code-block:: python

    print('hello')
.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_98.png
    :align: center
    :width: 240px

    Test only.
.. code-block:: json

    { "k": "v" }

.. separator: 5

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
